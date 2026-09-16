# Sampling Task Runtime 深化设计

- 日期：2026-08-26
- 状态：待实现
- 来源：[Architecture review — Titan](architecture-review-20260826-142145.md) 第 1 项
- 影响范围：`monitor_service`、`process_service` 及其测试

## 1. 决策摘要

新增 crate 内部 module `core::sampling_task_runtime`，把主机监控与进程采样重复的任务状态、worker 生命周期和 Session teardown 竞态处理放到一个深 module 中。

`MonitorService` 与 `ProcessService` 继续作为两个独立 adapter，各自保留：

- worker 与采样循环；
- 远端脚本和输出解析；
- CPU / 网络 / 进程差值基线；
- 快照模型和事件名；
- 采样错误文案及未来独立的节奏、重试策略。

本设计不创建通用“长任务框架”，也不把 SFTP 纳入。当前只有两类 SSH 采样任务证明了这条 seam；范围扩大等出现第三个相同需求后再决定。

## 2. 当前问题

### 2.1 重复实现

`monitor_service.rs` 和 `process_service.rs` 分别实现了同一组非平凡行为：

| 行为 | Monitoring | Process sampling |
| --- | --- | --- |
| 从安全存储读取运行时凭据 | 内联实现 | `load_credentials` |
| 注册 `Pending` 任务并发事件 | 重复 | 重复 |
| worker 启动后迁移 `Running` | 重复 | 重复 |
| `Pending → Running → Done/Failed` 校验 | 重复 | 重复 |
| worker panic 转 `Failed` | 重复 | 重复 |
| 快照仅在任务存活时提交 | 重复 | 重复 |
| 快照事件发送失败后停 worker 并转 `Failed` | 重复 | 重复 |
| 单任务、单 Session、全局停止 | 重复 | 重复 |
| 拒绝 teardown 后迟到启动 | 缺失 | `closed_sessions` |

两份实现已经发生行为漂移。更严重的是，当前 `start_monitoring` 可在 `SessionManager` 已取得 HostConfig、随后 Session teardown 的窗口中继续注册任务；`ProcessService` 有 tombstone 防护，`MonitorService` 没有。

### 2.2 当前并发缝隙

即使直接把 `closed_sessions` 复制到 `MonitorService`，仍会保留以下重复竞态：

1. `start` 注册任务后释放锁，再发送 `Pending`；teardown 可能先发送 `Done`，随后迟到的 `Pending` 让前端回到非终态。
2. 快照先在锁内提交、释放锁后再 emit；teardown 可能在两者之间完成，形成 teardown 后的迟到快照事件。
3. 状态、快照和 Session tombstone 分散在多把锁中，正确性依赖每个调用点维持相同锁顺序。

因此根因不是缺少一个 guard，而是任务 registry、事件顺序和 Session 关闭状态没有共同的权威实现。

## 3. 目标与非目标

### 3.1 目标

- 两个 adapter 通过同一个 interface 获得完全一致的任务生命周期。
- Session teardown 与迟到 start、状态迁移、快照提交之间有单一串行化点。
- 对外 command、事件名、JSON 模型和错误码保持兼容。
- 生命周期测试只通过新 module 的 interface 验证，修复一次覆盖两个 adapter。
- 凭据读取失败时不注册任务、不启动线程、不发送事件。

### 3.2 非目标

- 不合并 `monitor_worker` 与 `process_worker`。
- 不合并脚本、解析、差值基线、错误语义或采样节奏。
- 不修改 `TaskInfo`、`TaskStatusEvent` 或前端 store。
- 不引入 trait object、worker registry、插件机制或假想的第三种采样任务。
- 不把 SFTP 的排队、取消和安全发布语义塞进该 module。
- 不新增 `Cancelled` 状态；显式 stop 继续沿用现有 `Done` 语义。

## 4. Module 与 seam

```text
MonitorService adapter                    ProcessService adapter
  monitor_worker                            process_worker
  monitor error mapping                     process error mapping
          │                                         │
          └──────── SamplingTaskRuntime<S> ──────────┘
                     crate-private seam
                     - credential loading
                     - task registry/state machine
                     - worker spawn/panic guard
                     - snapshot commit + event ordering
                     - stop / stop_session / stop_all
                     - closed Session tombstones
```

新 module 的删除测试明确通过：删除后，上述生命周期和竞态处理会重新散回两个 adapter。worker 仍是独立 implementation，因此该 seam 不会形成 ADR-0001 明确拒绝的“超级 worker”。

### 4.1 文件位置

- 新增 `src-tauri/src/core/sampling_task_runtime.rs`
- 新增 `src-tauri/src/core/sampling_task_runtime_test.rs`
- `src-tauri/src/core/mod.rs` 注册 module
- `monitor_service.rs`、`process_service.rs` 改为薄 adapter
- 重写两份 service 测试中直接访问 `tasks` / `snapshots` 的生命周期测试
- 调整 `commands/monitor_test.rs`、`commands/process_test.rs`、`session_manager_test.rs`，不再构造领域专属 TaskHandle

## 5. Interface 草案

以下是约束形状，不要求逐字采用命名；实现时应维持相同的小 interface，不额外暴露 registry 或迁移函数。

```rust
pub(crate) struct SamplingTaskSpec {
    pub(crate) task_type: &'static str,
    pub(crate) snapshot_event: &'static str,
    pub(crate) error_code: &'static str,
    pub(crate) worker_panic_detail_key: &'static str,
    pub(crate) snapshot_emit_detail_key: &'static str,
}

pub(crate) struct SamplingWorkerInput {
    pub(crate) host: HostConfig,
    pub(crate) password: Option<String>,
    pub(crate) passphrase: Option<String>,
    pub(crate) session_id: String,
    pub(crate) shutdown: Arc<AtomicBool>,
}

#[derive(Clone)]
pub(crate) struct SamplingTaskSink<R: Runtime, S> {
    // runtime、app、taskId、sessionId；均为私有实现细节
}

impl<R: Runtime, S: Clone + Serialize + Send + 'static> SamplingTaskSink<R, S> {
    /// 仅在任务仍为 Running 时提交并发送一份结构化快照。
    pub(crate) fn publish(&self, snapshot: S);

    /// 把当前 Running 任务迁移为 Failed，并发送一次结构化错误。
    pub(crate) fn fail(&self, detail_key: &'static str, detail_param: String);
}

#[derive(Clone)]
pub(crate) struct SamplingTaskRuntime<S> {
    // spec + Arc<Mutex<SamplingTaskState<S>>
}

impl<S: Clone + Serialize + Send + 'static> SamplingTaskRuntime<S> {
    /// 使用 adapter 的固定任务描述创建空 runtime。
    pub(crate) fn new(spec: SamplingTaskSpec) -> Self;

    /// 读取凭据、原子注册任务并启动受保护的领域 worker。
    pub(crate) fn start<R, F>(
        &self,
        app: AppHandle<R>,
        session_id: String,
        host: HostConfig,
        worker: F,
    ) -> Result<TaskInfo, AppError>
    where
        R: Runtime,
        F: FnOnce(SamplingWorkerInput, SamplingTaskSink<R, S>) + Send + 'static;

    /// 停止并移除一个任务；不存在时返回 false。
    pub(crate) fn stop<R: Runtime>(&self, app: &AppHandle<R>, task_id: &str) -> bool;

    /// 关闭一个 Session 的全部任务、快照，并永久拒绝该 runtime 上的迟到启动。
    pub(crate) fn stop_session<R: Runtime>(&self, app: &AppHandle<R>, session_id: &str);

    /// 应用退出时停止全部任务并清空快照。
    pub(crate) fn stop_all<R: Runtime>(&self, app: &AppHandle<R>);

    /// 返回 Session 最近一次成功提交的快照。
    pub(crate) fn latest_snapshot(&self, session_id: &str) -> Option<S>;
}
```

`SamplingTaskSpec` 是两个真实 adapter 的静态描述，不是扩展注册表。建议常量如下：

| 字段 | Monitoring | Process sampling |
| --- | --- | --- |
| `task_type` | `monitor` | `process` |
| `snapshot_event` | `monitor:snapshot` | `process:snapshot` |
| `error_code` | `MonitorError` | `ProcessError` |
| panic detail key | `监控工作线程异常退出: {0}` | `进程工作线程异常退出: {0}` |
| emit detail key | `监控快照推送失败: {0}` | `进程快照推送失败: {0}` |

领域 worker 返回的采集错误仍由 adapter 选择 detail key，再调用 `sink.fail(...)`。runtime 只负责使用 spec 中的稳定错误码组装 `AppErrorInfo` 和执行终态迁移。

## 6. 内部状态与不变量

runtime 使用一个毒化容忍的 `Mutex<SamplingTaskState<S>>` 持有：

```text
tasks: HashMap<taskId, { TaskInfo, shutdown }>
snapshots: HashMap<sessionId, S>
closedSessions: HashSet<sessionId>
```

单锁是有意选择：这些集合共同维护“关闭后不可注册、不可迁移、不可提交快照”的一个不变量。当前采样频率为每任务 2 秒一次，临界区只做内存更新和 Tauri event 分发，不执行 SSH、解析或 sleep。只有 profiling 证明跨 Session 事件分发竞争成为瓶颈时，才升级为每 Session 锁；在此之前不引入锁分片。

必须保持以下不变量：

1. 状态机只有 `Pending → Running → Done | Failed`；终态不可覆盖。
2. task 不存在或不是 `Running` 时，快照提交和事件发送都被拒绝。
3. `stop` 移除 task 后，worker 的迟到快照、错误和退出结果全部无效。
4. `stop_session` 在同一临界区写入 tombstone、移除该 Session 的 task、设置 shutdown、删除快照。
5. tombstone 写入后，同一 Session 的任何新 `start` 返回 `SessionNotFound`，且无 task、线程或事件副作用。
6. 凭据读取发生在 task 注册之前；读取失败保持 runtime 完全不变。
7. registry 状态先更新，随后发送对应事件；同一 task 的状态事件不可倒序。
8. 事件 payload 保持 camelCase，时间戳继续使用毫秒。

### 6.1 为什么状态事件在锁内发送

`Pending`、`Running` 和终态事件必须与同一 task 的状态变更串行化。若先释放锁再 emit，teardown 可在中间插入，导致前端收到 `Done → Pending`。

因此 runtime 在状态锁内调用 `AppHandle::emit`，但绝不在锁内执行 SSH、worker、解析或等待。`task:status` 发送失败继续保持当前兼容行为：后端 registry 已更新，不递归制造第二个错误。

快照的“检查存活 → 写缓存 → emit”同样在一个临界区完成。emit 失败时，runtime 在原临界区设置 shutdown 并把任务迁移为 `Failed`，随后发送唯一的 Failed 状态事件。这保证 teardown 完成后不会再出现迟到快照事件。

## 7. 生命周期流程

### 7.1 start

1. 从 `HostConfig` 的安全引用读取 password / passphrase。
2. 生成 taskId、`TaskInfo(Pending)` 和 shutdown flag。
3. 加锁；若 Session 已 tombstone，返回 `SessionNotFound`。
4. 注册 task，发送 `Pending`，解锁。
5. 创建 worker 线程。
6. worker 线程先通过 runtime 迁移 `Running`；若 task 已被 stop，则不执行领域 worker。
7. 在 `catch_unwind` 内调用 adapter 传入的 worker closure。
8. closure 正常返回时尝试迁移 `Done`；已 `Failed` 或已移除时迁移被拒绝。
9. panic 时提取 panic 文本并迁移 `Failed`。

第 6 步必须以迁移结果为 gate。否则 start 与 teardown 竞争时，即使 task 已被移除，领域 worker 仍会建立共享 exec 连接并执行一次采样。

### 7.2 publish / fail

- `publish(snapshot)`：仅 `Running` task 可写入以该 task 的权威 sessionId 为键的缓存并发送领域快照事件。
- 快照 emit 失败：设置 shutdown，迁移 `Failed`，使用 spec 的 emit 错误 detail key。
- `fail(key, param)`：仅 `Running` task 可迁移 `Failed`；worker 随后正常返回产生的 `Done` 被状态机拒绝。

### 7.3 stop / stop_session / stop_all

- `stop(taskId)`：原子移除 handle 并设置 shutdown；非终态任务在解锁后发送一个 `Done`，终态任务不重复发送。
- `stop_session(sessionId)`：先建立 tombstone，再移除匹配任务和快照；每个非终态任务在解锁后发送一个 `Done`。其他 Session 不受影响。
- `stop_all()`：用于应用退出兜底，移除全部任务、设置 shutdown、清空快照并补发必要的 `Done`。应用退出后不存在重启请求，因此无需为所有历史 Session 扩充 tombstone 集合。

## 8. Adapter 形状

`MonitorService` 和 `ProcessService` 的公共 interface 保持不变，避免 command 和前端迁移：

```text
start_*  → runtime.start(..., domain worker closure)
stop_*   → runtime.stop(...)
stop_session → runtime.stop_session(...)
stop_all → runtime.stop_all(...)
get_*_status → runtime.latest_snapshot(...)
```

两个 service 仅持有：

- 对应的 `SamplingTaskRuntime<MonitorSnapshot | ProcessSnapshot>`；
- 当前已经存在的 `SharedExecRegistry`，供各自 worker 解析共享 exec capability。

`monitor_worker.rs` 和 `process_worker.rs` 无需改造。它们继续接受各自的 Params、shutdown、snapshot callback 和 error callback；adapter 只把 callback 接到 `SamplingTaskSink`。

## 9. TDD 与测试迁移

严格按 red → green → refactor 执行。

### 9.1 先新增 runtime interface 测试

在 `sampling_task_runtime_test.rs` 通过 mock Tauri app 和最小可序列化快照覆盖：

1. 成功路径发送 `Pending → Running → snapshot → Done`，registry 先于事件更新。
2. 密码引用缺失时不注册、不发事件、不调用 worker。
3. `stop_session` 后 start 返回 `SessionNotFound`；Monitoring 与 Process 共用该保证。
4. 使用 barrier 制造 start / teardown 竞争，断言不会出现 `Done → Pending/Running`。
5. stop 后迟到 snapshot、fail、正常退出均不产生事件或缓存。
6. `Failed` 后的 `Done` 被拒绝，终态只发送一次。
7. worker panic 产生对应 spec 的结构化 Failed 错误。
8. snapshot emit 失败设置 shutdown 并产生唯一 Failed。
9. `stop_session` 只清理目标 Session，并为每个非终态任务发送一次 Done。
10. Mutex 被毒化后所有 interface 仍可使用。

### 9.2 Adapter 测试只保留领域连接

- `monitor_service_test.rs`：保留共享 exec registry → monitor worker → `MonitorSnapshot` 的真实链路，以及 monitor 错误映射。
- `process_service_test.rs`：保留共享 exec registry → process worker → `ProcessSnapshot` 的真实链路，以及 process 错误映射。
- 删除两边直接调用私有 `transition_task_status`、panic guard、snapshot commit helper 的重复测试；这些行为由 runtime interface 测试替代。
- command 与 `SessionManager` 测试通过 service 的公开 start/stop seam 建立状态，不再直接写 `tasks` / `snapshots` HashMap。

旧测试不是在新测试之上再保留一层；共享行为迁移到新 interface 后，应删除等价的 adapter 内部测试。

## 10. 实施顺序

1. 新增失败的 runtime interface 测试，包含 monitor 缺失的 teardown/start 回归用例。
2. 实现 `SamplingTaskRuntime<S>`，只做到测试通过。
3. 先迁移 `MonitorService`，保持 command 与事件 contract 不变。
4. 再迁移 `ProcessService`，删除 `closed_sessions` 和重复 helpers。
5. 调整 command / SessionManager 测试，删除对 TaskHandle 与内部 HashMap 的访问。
6. 运行 `cargo fmt`、`cargo test`，并检查两个 worker 测试仍独立通过。

## 11. 验收标准

- `monitor_service.rs` 和 `process_service.rs` 不再各自定义 TaskHandle、状态迁移、panic guard、快照存活检查、凭据读取或 Session tombstone。
- Monitoring 与 process sampling 在 Session teardown 后都拒绝迟到 start。
- 任一 task 最多发送一个终态状态事件；终态后无快照事件。
- 显式 stop、Session teardown、worker error、worker panic、snapshot emit failure 均有自动化测试。
- `monitor_worker` 与 `process_worker` 的脚本、解析、基线和循环保持独立。
- Tauri commands、事件名、JSON payload、错误码无变更。
- Rust 方法保留中文注释，代码通过 `cargo fmt` 与完整 `cargo test`。

## 12. ADR 影响

本设计符合 ADR-0001：共享的是任务生命周期实现，不是采样业务循环或 SSH 脚本。两个 worker 继续独立演进，`SharedExecRegistry` 仍是唯一共享的传输基础设施。

本次无需新增 ADR。只有未来决定合并采样节奏、重试命运或 worker 时，才需要重新打开 ADR-0001。
