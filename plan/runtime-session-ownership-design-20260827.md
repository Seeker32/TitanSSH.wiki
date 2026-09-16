# Runtime Session Ownership 深化设计

- 日期：2026-08-27
- 状态：待实现
- 来源：[Architecture review — Titan](architecture-review-20260826-142145.md) 第 3 项
- 影响范围：`session_manager`、应用装配、Monitoring / process / File Transfer / host identity commands 及相关测试

## 1. 决策摘要

原地深化现有 `SessionManager`，不新增通用 lifecycle module。

`SessionManager` 改为可廉价克隆的 `Arc<Inner>` ownership module。私有 `Inner` 唯一创建并持有：

- Runtime Session 索引；
- `MonitorService`；
- `ProcessService`；
- `SftpService`；
- `HostIdentityService`；
- `SharedExecRegistry`。

`SharedExecRegistry` 不再由 production 或 command tests 创建并传入。`MonitorService`、`ProcessService` 与 teardown 所用 registry 只能在 `SessionManager` 的私有装配函数中产生，因此错误 alias 从构造 interface 中消失。

Tauri 只管理一个 `SessionManager` state。commands 从它取得对应 adapter 的廉价 clone handle，再直接调用 adapter 的领域 interface。SessionManager 不转发 Monitoring、process sampling 或 File Transfer 的领域方法，因此不会变成 god module。

Terminal 退出闭包只捕获一个 `SessionManager` clone；显式关闭、Terminal 自然退出和应用退出最终进入同一个私有 teardown implementation。

本设计不增加 trait、DI 容器、资源 hook 列表、teardown DAG 或新文件。现有 `session_manager.rs` 就是正确 seam。

## 2. 现状与根因

### 2.1 错误装配是合法输入

当前构造 interface：

```rust
SessionManager::new(
    monitor_service,
    process_service,
    sftp_service,
    identity_service,
    exec_registry,
)
```

caller 必须知道隐藏不变量：`monitor_service`、`process_service` 和 `SessionManager` 必须共享同一个 `SharedExecRegistry` 实例。类型系统无法阻止 caller 传入三个互不相关的实例。

当前 `SessionManager::new` 在 Rust 源码中有 11 个调用点：production 1 个、command tests 2 个、SessionManager tests 8 个。每个调用点都重复生产装配知识；对应位置也重复创建 registry。

### 2.2 Terminal exit 暴露 ownership graph

`open_session` 为 Terminal 退出闭包分别 clone：

- Session map；
- Monitoring adapter；
- process sampling adapter；
- File Transfer adapter；
- shared exec registry；
- host identity adapter；
- Tauri app 与 sessionId。

闭包再把其中八项传给 `cleanup_registered_session`。这不是 Terminal 所需的 interface，而是整个 Runtime Session ownership graph 的 implementation 泄漏。

### 2.3 Teardown 已集中，但还不够深

当前显式关闭、Terminal 退出与应用退出已经复用 `cleanup_registered_session`，方向正确；问题是函数仍要求 caller 携带完整依赖图。删除该函数会让 teardown 顺序散回三个 exit caller，说明它有深度；把依赖也收进去即可完成深化，无需另建抽象。

### 2.4 当前基线已变化

评审第 1 项已经落地为 `sampling_task_runtime`。本设计以当前代码为基线：Monitoring 与 process sampling 已共享任务生命周期 implementation，但仍是两个独立 adapter，并继续共享同一 exec registry。这里不重做或扩展 sampling runtime。

## 3. 目标与非目标

### 3.1 目标

- 构造 interface 无法表达错误的 exec registry alias。
- production 和 tests 使用同一条 Runtime Session 装配路径。
- Terminal exit closure 只依赖一个 ownership handle。
- 显式关闭、Terminal exit、host identity reject 和 app exit 复用同一 teardown implementation。
- teardown 的线性化点、顺序、幂等与 orphan sweep 留在 seam 后。
- adapters 保持独立，可继续分别测试和演进。
- command、event、camelCase JSON、错误码与用户行为保持兼容。

### 3.2 非目标

- 不合并 Terminal、File Transfer、Monitoring、process sampling 或 host identity implementation。
- 不建立通用 `SessionResource` trait 或 cleanup hook registry。
- 不支持动态添加 capability；当前六个 adapter 是固定事实。
- 不增加 `CloseReason`、generation、lease 或 teardown rollback。
- 不用 `Drop` 触发 teardown；资源回收需要 `AppHandle`、事件和明确顺序。
- 不改变“终端标签是会话锚点”，也不实现后台保活 Session。
- 不顺带合并 `host_config` 与 `host_key_verifier`；当前收益不足。

## 4. 依赖分类与 seam

所有依赖均为 **in-process**：具体 adapter 已存在，状态通过 `Arc` / clone handle 共享，不涉及远程 port，也不需要为测试新增 mock trait。

```text
Tauri commands
      │
      ▼
SessionManager ownership seam
  ├── Session registry + Terminal control
  ├── teardown linearization/order
  ├── MonitorService adapter ─────┐
  ├── ProcessService adapter ─────┼── one SharedExecRegistry
  ├── SftpService adapter         │
  └── HostIdentityService adapter ┘
```

module 的删除测试通过：删除后，registry alias、Terminal exit ownership、teardown 顺序和 app-exit orphan sweep 会重新散回 `lib.rs`、commands 与 tests。

## 5. Design It Twice：候选 interface

### 5.1 方案 A：新增三入口 runtime module

新增 `core::runtime_session`，尝试把外部 ownership interface 收到 `install`、`open`、`teardown` 三个入口，并由 `install` 注册全部 Tauri state。

优点是入口数量少，production 装配最短。缺点是它把 Tauri builder 泛型带进 core，且 write / resize / list 等现有 Session 操作仍必须有落点；表面三入口并没有真正减少 caller 需要知道的行为。它还会在已有 `SessionManager` 外再包一层。

结论：拒绝。seam 位置偏外，新增 module 主要是安装 wrapper。

### 5.2 方案 B：lifecycle hooks + DAG + Session lease

每个 adapter 注册 open / close / sweep hooks，以依赖图编译 teardown 顺序；caller 先取得带 generation 的不透明 lease，再启动 capability。

该方案对动态 adapter、替换实现、open rollback 和复杂顺序有最高灵活性，但 caller 与 tests 必须学习 builder、adapter ID、DAG、lease 和 wiring error。当前 capability 固定，cleanup 均为进程内具体调用，也没有第二种 production adapter。

结论：拒绝。深度不抵新增 interface 成本；属于为未来扩展预付复杂度。

### 5.3 方案 C：原地深化 SessionManager

`SessionManager` 使用一个私有 `Arc<RuntimeSessionState>`，零参 production 构造负责完整装配；commands 通过固定、具名的 accessor 取得独立 adapter。Terminal exit 捕获 manager clone 并调用私有 teardown。

优点是复用正确 seam、最少文件、保持具体类型和现有调用语义；缺点是 SessionManager 多持有几个 adapter handle，commands 需要一次机械迁移到单一 Tauri state。

结论：采用。

### 5.4 比较

| 方案 | Interface 成本 | Locality | 当前 leverage | 主要问题 |
| --- | --- | --- | --- | --- |
| A：新 runtime wrapper | 中 | 中 | 低 | core 与 Tauri 安装耦合，重复 seam |
| B：hooks + DAG + lease | 高 | 高 | 低 | 动态扩展尚不存在，YAGNI |
| C：深化 SessionManager | 低 | 高 | 高 | 少量 command 机械迁移 |

## 6. 推荐 interface

以下代码用于约束形状，命名可在实现时微调，但不要扩大 interface。

```rust
#[derive(Clone)]
pub struct SessionManager {
    inner: Arc<RuntimeSessionState>,
}

struct RuntimeSessionState {
    sessions: Mutex<HashMap<String, SessionHandle>>,
    monitor_service: MonitorService,
    process_service: ProcessService,
    sftp_service: SftpService,
    identity_service: HostIdentityService,
    exec_registry: SharedExecRegistry,
}

impl SessionManager {
    /// 创建完整且 alias 正确的 Runtime Session ownership module。
    pub fn new() -> Self {
        Self::assemble(SftpService::new(), HostIdentityService::new())
    }

    /// 测试构造：只替换已有真实变化点，不允许注入 sampling adapter 或 registry。
    #[cfg(test)]
    pub(crate) fn with_adapters(
        sftp_service: SftpService,
        identity_service: HostIdentityService,
    ) -> Self {
        Self::assemble(sftp_service, identity_service)
    }

    /// 私有唯一装配点；同一 registry 同时交给两个 sampling adapter 和 teardown。
    fn assemble(
        sftp_service: SftpService,
        identity_service: HostIdentityService,
    ) -> Self;

    /// 返回 Monitoring adapter 的廉价 clone handle。
    pub(crate) fn monitoring(&self) -> MonitorService;

    /// 返回 process sampling adapter 的廉价 clone handle。
    pub(crate) fn processes(&self) -> ProcessService;

    /// 返回 File Transfer adapter 的廉价 clone handle。
    pub(crate) fn file_transfer(&self) -> SftpService;

    /// 返回 host identity adapter 的廉价 clone handle。
    pub(crate) fn host_identity(&self) -> HostIdentityService;

    /// 三类退出路径共用的唯一单 Session teardown implementation。
    fn cleanup_registered_session<R: Runtime>(
        &self,
        session_id: &str,
        app: &AppHandle<R>,
    ) -> bool;
}
```

现有 `open_session`、`close_session`、`shutdown_all`、`list_sessions`、`write_terminal`、`resize_terminal`、`host_config` 与 `host_key_verifier` 保留语义。adapter accessor 是固定具名方法，不接受类型键或字符串键，不构成通用 service locator。

测试如需预置 shared exec entry，可在 `session_manager` 自身测试 module 使用 crate-private `#[cfg(test)]` internal seam；production caller 不能取得或替换 registry。

## 7. 构造与 caller 形状

### 7.1 Production

```rust
let session_manager = SessionManager::new();

tauri::Builder::default()
    .setup(|app| {
        app.state::<SessionManager>()
            .host_identity()
            .init_trust_store(app.handle())?;
        Ok(())
    })
    .manage(session_manager)
```

不再分别 `.manage(MonitorService)`、`.manage(ProcessService)`、`.manage(SftpService)`、`.manage(HostIdentityService)`，因此 command 不可能取得与 teardown 不同的 adapter instance。

### 7.2 Domain command

Monitoring command 仍直接调用 Monitoring adapter：

```rust
let host = session_manager.host_config(&session_id)?;
let verifier = session_manager.host_key_verifier(&app, &session_id)?;
let monitoring = session_manager.monitoring();

run_blocking_op(move || {
    monitoring.start_monitoring(session_id, host, verifier, app)
})
.await
```

Process 和 File Transfer commands 使用对应 accessor；SessionManager 不增加 `start_monitoring`、`enqueue_download` 等转发方法。

### 7.3 Terminal exit

```rust
let owner = self.clone();
let cleanup_session_id = session_id.clone();
let cleanup_app = app.clone();

terminal_service::start_terminal_session(
    app,
    host,
    session_id.clone(),
    command_rx,
    shutdown,
    runtime_status,
    verifier,
    Box::new(move || {
        owner.cleanup_registered_session(&cleanup_session_id, &cleanup_app);
    }),
);
```

closure 不再知道 Session map 或任何 adapter 清单。

## 8. Ownership 不变量

1. `SharedExecRegistry` 只在私有 `assemble` 中创建一次。
2. Monitoring、process sampling 与 teardown 永远引用该同一 registry。
3. 一个 `sessionId` 最多对应一个活跃 `SessionHandle`。
4. 从 `sessions` 移除是 teardown 线性化点；只有移除成功者执行后续副作用。
5. adapter clone 是操作 handle，不拥有 Runtime Session，也不能延长 Session lifetime。
6. Terminal exit、显式 close、host identity reject 与 app exit 不复制 teardown implementation。
7. adapter 方法调用不持有 Session map 锁，避免锁跨 worker、事件或连接操作。
8. Terminal、File Transfer、Monitoring、process sampling 与 host identity 保持独立 implementation。

## 9. Teardown 语义

保持当前可观察行为和顺序：

1. 从 Session map 移除 handle；不存在则返回 `false`。
2. 取消该 Session 的 host-identity waiters，并清除仅本次接受状态。
3. 设置 Terminal shutdown flag，发送 `TerminalCommand::Close`。
4. `MonitorService::stop_session`：建立 tombstone、停止任务并清快照。
5. `ProcessService::stop_session`：建立 tombstone、停止任务并清快照。
6. `SharedExecRegistry::remove`：推进 Session epoch，拒绝迟到建连结果回插。
7. `SftpService::cleanup_session`：关闭 capability 与 transfer pool，取消活动任务。

`cleanup_registered_session` 先在短临界区取得 teardown 所有权，随后在锁外执行第 2–7 步。

### 9.1 各 exit caller

- 显式 `close_session`：`true → Ok(())`，`false → SessionNotFound`。
- Terminal exit callback：忽略 `false`，因为显式关闭可能已经获胜。
- host identity reject：继续忽略重复 close 的 `SessionNotFound`。
- `shutdown_all`：对快照出的所有 sessionId 调用同一 cleanup，随后执行 orphan sweep。

### 9.2 App exit orphan sweep

逐 Session cleanup 后保留现有兜底：

1. `monitor_service.stop_all`；
2. `process_service.stop_all`；
3. `sftp_service.cleanup_all`；
4. `identity_service.cancel_all`；
5. `exec_registry.clear`。

该 sweep 覆盖不在 Session map 中、或与 shutdown 竞争后迟到的条目。`shutdown_all` 可被 `ExitRequested` 与 `Exit` 重复调用。

### 9.3 错误处理

- teardown 单向、best-effort，不回滚已完成的回收。
- Terminal close channel 已断开时记录 warning，并继续后续 adapter cleanup。
- 现有 adapter cleanup 返回 `()`；不新增聚合错误类型。
- 不因某一项已幂等完成而跳过其他项。

## 10. TDD 与测试迁移

严格执行 red → green → refactor；先改测试使其只接受单一 ownership root，再实现结构调整。

### 10.1 Ownership interface tests

1. 零参构造后，显式 close 同时停止 Monitoring、process sampling、SFTP、host identity waiter 与 shared exec entry。
2. 显式 close 与 Terminal exit 并发，只有一个 caller 取得 Session handle，终态/取消副作用最多一次。
3. Terminal 启动失败仍自动清除 Session 与 SFTP registration。
4. shared exec teardown 只回收目标 Session，其他 Session 不受影响。
5. `shutdown_all` 重复调用仍为空，并清理不在 Session map 中的 orphan exec entry。
6. teardown 后的迟到 sampling start 被现有 sampling runtime tombstone 拒绝。

并发测试直接竞争私有 cleanup method；不为记录调用顺序增加 trait 或 fake participant。顺序的正确性通过最终状态、迟到 start 和重复终态事件验证。

### 10.2 Command integration tests

- mock app 只 `.manage(SessionManager::new())` 或 `.manage(SessionManager::with_adapters(...))`。
- Monitoring / process tests 用 manager accessor 取得 adapter 以预置快照或任务。
- 删除所有 command tests 中的 `SharedExecRegistry::new()` 与五参数 manager 构造。
- SFTP 与 host identity commands 验证取得的是 manager 内同一 adapter handle。

### 10.3 保留的 adapter tests

各 adapter 的领域测试继续独立：

- Terminal：PTY、SSH IO、状态事件；
- File Transfer：连接池、取消、安全发布、冲突策略；
- Monitoring / process：脚本、解析、采样事件；
- host identity：challenge、trust store；
- shared exec：resolve、epoch、回收竞态。

ownership tests 不复制这些 implementation 测试。

## 11. 实施顺序

1. 先迁移 `session_manager_test.rs` 的构造 helper 到零参 `new`，添加 close 竞争测试并确认失败。
2. 引入 `Arc<RuntimeSessionState>`，把 free cleanup function 收为私有 method，使 ownership tests 通过。
3. 增加固定 adapter accessors，把 `lib.rs` 改为只管理 `SessionManager`。
4. 依次迁移 Monitoring、process、SFTP、host identity commands；不改 command contract。
5. 迁移 command tests，删除重复 registry wiring。
6. 删除五参数构造和 Terminal exit 的六个 dependency clones。
7. 运行 `cargo fmt` 与完整 `cargo test`。

## 12. 验收标准

- `SessionManager::new()` 不接受 adapter 或 registry 参数。
- production 与 command tests 不再创建 `SharedExecRegistry` 来装配 SessionManager。
- Tauri runtime 只管理一个 `SessionManager` ownership root。
- Terminal exit closure 只捕获 manager、sessionId 与 app，不捕获 adapter 清单。
- `cleanup_registered_session` 不再有 `too_many_arguments`，也不再是 free function。
- 三条 exit path 的 teardown 可观察行为与当前版本一致。
- Monitoring 与 process sampling 仍是两个 adapter，worker / script / parsing / errors 不合并。
- Terminal tab 关闭仍触发完整 Session teardown；Process tab 关闭仍不影响 Session。
- 新增/迁移测试覆盖 success、failure、重复 close、close race 与 orphan sweep。
- 所有新增 Rust 方法有中文注释；代码通过 `cargo fmt` 和完整 `cargo test`。

## 13. ADR 影响

本设计强化 ADR-0001：共享的仍只是 exec 传输基础设施，Monitoring 与 process sampling 的业务循环保持独立。

本设计强化 ADR-0002：Terminal tab 只发出关闭意图，Runtime Session lifetime 与所有 capability teardown 继续完全归 `SessionManager`。

不需要新增 ADR。只有未来要支持 Runtime Session 脱离 Terminal tab 存活，或 capability 动态注册 / 第三方扩展时，才需要重新决策 ownership seam。
