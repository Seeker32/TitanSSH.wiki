# Long Task Projection 深化设计

- 日期：2026-08-26
- 状态：待实现
- 来源：[Architecture review — Titan](architecture-review-20260826-142145.md) 第 2 项
- 影响范围：前端 Monitoring / Process projection、`task:status` 事件模型、Session teardown 与相关测试

## 1. 决策摘要

新增前端 module `long-task`，作为 `task:status` 的唯一监听者，把 Monitoring 与 Process sampling 重复且已经漂移的任务关联逻辑收拢到一个深 module 中。

该 module 负责：

- Runtime Session 有效性；
- `taskType + sessionId` 到当前 task 的关联；
- start invoke 与早到事件的竞态；
- Session teardown 与迟到 invoke / event 的竞态；
- 未知事件的有界缓存和丢弃；
- React 所需的当前任务订阅。

Monitoring 与 Process sampling 继续作为两个 adapter，各自保留快照、展示状态和 command 名称。共享 module 不接管监控指标、网卡趋势、进程排序或进程快照。

同时扩充 `TaskStatusEvent`，让后端发送 `taskType` 与必填的 `sessionId`。没有这两个字段，前端无法在事件到达时判断其归属，只能猜测性缓存；仅移动现有 Map 不能解决根因。

## 2. 当前问题与根因

### 2.1 同一事件被两个 store 重复消费

`monitor.ts` 与 `process.ts` 都监听全局 `task:status`，但当前事件只有：

```ts
{ taskId, status, error }
```

当 Monitoring 的 `Pending` / `Running` 事件先于 `start_monitoring` invoke 返回时：

1. Monitor store 不认识 taskId，缓存事件；
2. Process store 同样不认识 taskId，也缓存同一事件；
3. invoke 返回后 Monitor store 建立关联并消费自己的缓存；
4. Process store 无法证明该事件不属于自己，缓存永久残留。

Process sampling 事件会对 Monitor store 造成对称问题。增加 taskId 前缀判断或在两个 store 中复制过滤规则，都依赖非契约字符串并继续保留两个权威实现。

### 2.2 teardown 规则已经漂移

Process store 为任务关联维护了：

- `sessionEpochs`；
- `ignoredTaskIds`；
- `closedSessions`；
- `startTokens`。

Monitor store 没有对应防护。因此 Session 在 `start_monitoring` invoke 未返回时关闭，迟到的 `TaskInfo` 会重新写入 `tasks` 与 `sessionTaskMap`；迟到的 `monitor:snapshot` 也会重新创建快照 projection。

Process store 虽有防护，但 `startMonitoring` 会主动从 `closedSessions` 删除当前 Session。`SessionStore.openSession` 依次等待 Monitoring 启动、再启动 Process sampling；如果 Session 在等待 Monitoring 时已经关闭，后续 Process start 仍可能重新打开前端 guard 并发起一次无效 invoke。后端 tombstone 会兜底拒绝，但前端 projection 的正确性不应依赖这个偶然顺序。

### 2.3 暴露的是实现数据，不是任务语义

两个 store 都向调用者暴露 `tasks`、`sessionTaskMap`、`pendingTaskEvents` 和关联 helper。调用者与测试必须理解多张 Map 的同步规则，module 很浅。真正需要的读 interface 只有“某 Session 的某类任务当前是什么状态”。

根因因此是：全局事件 seam 缺少归属字段，且任务关联、Session 有效性和竞态处理没有单一权威 implementation。

## 3. 目标与非目标

### 3.1 目标

- `task:status` 在前端只注册一个 listener、只投影一次。
- 事件可由结构化字段直接定位到 `taskType + sessionId`，React 不解析 taskId。
- invoke 返回前的合法事件 latest-wins，返回后立即补投。
- 未关联事件只在对应 scope 正在 start 时缓存；否则直接丢弃，缓存有界。
- Session 关闭后，迟到 task 结果、task 事件以及两类快照均不能重建 projection。
- Monitoring 与 Process sampling 通过同一 interface 获得一致的 start / stop / teardown 语义。
- UI 只订阅当前 task，不学习内部 Map、epoch、ignored ID 或 token。

### 3.2 非目标

- 不合并 `monitor.ts` 与 `process.ts` 的领域快照状态。
- 不把 SFTP 任务纳入；其状态、进度、取消与安全发布语义不同，且使用独立事件。
- 不创建可注册任意 task kind 的插件系统；当前只支持 `monitor` 与 `process` 两个真实 adapter。
- 不改变后端任务状态机 `Pending → Running → Done | Failed`。
- 不让 React store 推断 task kind、Session 或终态。
- 不在本次设计中重构 `SessionStore.openSession` 的整体编排。

## 4. 事件 contract

`TaskStatusEvent` 改为完整的自描述 payload：

```ts
export type SamplingTaskType = 'monitor' | 'process';

export interface TaskStatusEvent {
  taskId: string;
  taskType: SamplingTaskType;
  sessionId: string;
  status: TaskStatus;
  error?: AppErrorInfo | null;
}
```

Rust 对应模型：

```rust
#[derive(Debug, Clone, Serialize)]
#[serde(rename_all = "camelCase")]
pub struct TaskStatusEvent {
    pub task_id: String,
    pub task_type: String,
    pub session_id: String,
    pub status: TaskStatus,
    pub error: Option<AppErrorInfo>,
}
```

`sessionId` 在事件中是必填字段。当前 `task:status` 只由 `SamplingTaskRuntime` 发出，而采样任务必须属于一个 Runtime Session；为假想的全局任务提前做 optional 会把歧义重新带回 interface。未来若出现真正的全局长任务，应单独证明是否复用此事件。

`SamplingTaskRuntime` 已持有完整 `TaskInfo`，所有状态迁移、stop 和 Session teardown 路径都能从 task handle 取得 `taskType` 与 `sessionId`，不需要新增查库或跨 module 依赖。

### 4.1 Contract 校验

共享 module 在 start invoke 返回后必须校验：

- `task.taskType` 等于请求的 task type；
- `task.sessionId` 等于请求的 Session；
- taskId 非空。

不匹配时不得建立关联，返回结构化前端错误供日志诊断。这是 IPC trust seam 的输入校验，不因实现最小化而省略。

## 5. Module 与 seam

```text
SessionStore
  activate / invalidate Session
             │
             ▼
      LongTaskProjection ────── 唯一 task:status listener
      - Session validity
      - start/event correlation
      - task association
      - teardown invalidation
      - React task subscription
          ▲              ▲
          │              │
 Monitor adapter     Process adapter
 monitor snapshot    process snapshot
 network trends      sorting / top-5
 monitor commands    process commands
```

文件建议：

- 新增 `src/stores/long-task.ts`；
- 新增 `src/test/long-task-store.test.ts`；
- 修改 `src/stores/monitor.ts`、`src/stores/process.ts`；
- 修改 `src/stores/session.ts`、`src/pages/HomePage.tsx`；
- 修改 `src/types/monitor.ts`；
- 修改 `src-tauri/src/models/session.rs` 与 `core/sampling_task_runtime.rs`；
- 调整 Rust contract 测试和现有 frontend store / integration 测试。

删除该 module 后，事件缓冲、Session token、start 关联和 teardown 过滤会重新散回两个 adapter，删除测试通过。module 的 interface 小于其 implementation，能够给调用者提供 leverage，并把竞态修复集中在一处形成 locality。

## 6. Interface 草案

以下是目标形状。内部 Zustand store、Map、Promise registry 与 token 均不得导出。

```ts
export const longTaskProjection = {
  /** 建立一个 Runtime Session 的前端有效期；每个 Session 只由 SessionStore 调用一次。 */
  activateSession(sessionId: string): void;

  /** 使 Session 及其所有 task scope 失效；不发送后端 stop。 */
  invalidateSession(sessionId: string): void;

  /** 供领域快照 adapter 拒绝 teardown 后的迟到快照。 */
  isSessionActive(sessionId: string): boolean;

  /** 执行 adapter 提供的 start invoke，并完成事件缓冲、关联和迟到结果拒绝。 */
  start(
    taskType: SamplingTaskType,
    sessionId: string,
    request: () => Promise<TaskInfo>,
  ): Promise<TaskInfo>;

  /** 查找当前关联并执行 adapter 提供的 stop invoke；成功后解除关联。 */
  stop(
    taskType: SamplingTaskType,
    sessionId: string,
    request: (taskId: string) => Promise<void>,
  ): Promise<void>;

  /** 非 React 调用者读取某 scope 的当前 task。 */
  getTask(taskType: SamplingTaskType, sessionId: string): TaskInfo | null;

  /** 注册唯一 task:status listener，返回清理函数。 */
  initListener(): Promise<() => void>;
};

/** React 只订阅一个 scope 的当前 task。 */
export function useLongTask(
  taskType: SamplingTaskType,
  sessionId: string | null,
): TaskInfo | null;
```

`request` closure 让两个 adapter 保留自己的 command 名称：

```ts
longTaskProjection.start('monitor', sessionId, () =>
  invoke<TaskInfo>('start_monitoring', { sessionId }));

longTaskProjection.start('process', sessionId, () =>
  invoke<TaskInfo>('start_process_monitoring', { sessionId }));
```

不增加 command registry、class hierarchy 或第三方依赖。共享 module 拥有竞态处理，adapter 只提供一次具体 I/O。

## 7. 内部状态与不变量

建议的私有状态：

```text
activeSessionTokens: Map<sessionId, token>
taskIdsByScope: Map<taskType + sessionId, taskId>
tasksById: Map<taskId, TaskInfo>
pendingEvents: Map<taskId, TaskStatusEvent>
inFlightStarts: Map<taskType + sessionId, { token, promise }>
```

`token` 在 `activateSession` 时生成，start 捕获当前 token。`invalidateSession` 删除 active token；同一异步结果只有在 token 仍相同时才能提交。这样一个 token 同时替代两个 store 中分散的 `closedSessions`、`sessionEpochs` 与 Session 级失效判断。

必须保持以下不变量：

1. 一个 scope 由 `(taskType, sessionId)` 唯一标识，同时最多关联一个当前 task。
2. 只有 active Session 可以 start、接收事件或接受快照。
3. `start` 在调用 request 前登记 in-flight，确保同步到达的首个事件也可缓冲。
4. 同一 scope 的并发 start 复用同一个 in-flight Promise，不产生第二个后端任务。
5. 未知 taskId 仅在事件所声明的 scope 正在 start 时缓存；没有 in-flight start 时直接丢弃。
6. 同一 taskId 的早到事件 latest-wins；invoke 返回时只补投匹配 taskId 的事件，并清理该 scope 的其余未知缓存。
7. invoke 失败时移除 in-flight 与该 scope 的缓存，不创建 task projection。
8. Session token 失效后，迟到 invoke 结果只返回给原调用者用于完成 Promise，不写入 projection。
9. `invalidateSession` 同步删除该 Session 的关联 task 和 pending event；后端 teardown 由 SessionManager 负责，前端不重复 stop。
10. stop invoke 失败时保留关联和状态；成功后解除 scope 关联，迟到事件因无关联、无 in-flight 而丢弃。
11. 状态更新仅接受同一个 taskId，旧 task 的事件不得覆盖新 task。
12. 所有对外方法保留中文注释，Zustand 更新保持不可变。

`activeSessionTokens` 使用 module 私有递增 token 即可，不需要 UUID、AbortController 或时钟。Session identity 本身仍以后端生成的 `sessionId` 为权威。

## 8. 生命周期流程

### 8.1 Session 激活

1. `open_session` 返回 `SessionInfo`；
2. SessionStore 建立 Session 与 terminal tab projection；
3. 紧接着调用 `activateSession(sessionId)`；
4. SFTP 初始化、Monitoring start、Process start 才可继续。

激活必须由 SessionStore 触发，不能由每个 adapter 在 `start` 中隐式完成。否则 teardown 后排队执行的第二个 adapter 会错误地重新激活 Session。

### 8.2 start 与早到事件

1. `start(type, sessionId, request)` 检查 active token；
2. 若该 scope 已在 start，返回同一 Promise；
3. 先登记 in-flight，再执行 request；
4. `task:status` 可能先到；listener 根据事件中的 type/session 定位 scope并缓存；
5. invoke 返回 `TaskInfo`，校验 contract；
6. token 仍有效时建立关联，并将匹配 taskId 的最新缓存状态覆盖到 `TaskInfo`；
7. 清理 in-flight 和该 scope 的剩余未知事件。

### 8.3 Session teardown

1. `close_session` 由后端统一 teardown；
2. 前端 `removeSessionProjection` 首先调用 `invalidateSession(sessionId)`；
3. LongTaskProjection 同步删除两类 task 与缓存；
4. Monitor / Process adapter 清理各自快照和展示状态；
5. 之后到达的 task 事件因 Session inactive 被丢弃；
6. 之后到达的 monitor/process snapshot 在 adapter 调用 `isSessionActive` 后被丢弃；
7. 尚未完成的 start invoke 因 token 不匹配不能提交。

`invalidateSession` 不发 `stop_monitoring` 或 `stop_process_monitoring`。这保持现有 Session teardown 单一权威：Terminal anchor 只触发 `close_session`，后端 SessionManager 负责完整清理。

### 8.4 stop

显式 stop 只用于 Session 仍存活但单独停止某类采样的未来或现有入口：

1. 按 scope 查当前 task；无关联则 no-op；
2. 用 taskId 调用 adapter 的 stop request；
3. 成功后解除 scope 关联；
4. 失败时保留 task，调用者可重试并展示错误。

## 9. Adapter 迁移

### 9.1 Monitor store 保留

- `snapshots`；
- `selectedInterfaces`；
- `networkTrends`；
- `applySnapshot`、网卡选择与趋势窗口逻辑；
- `monitor:snapshot` listener；
- `fetchSnapshot`。

移除：`tasks`、`sessionTaskMap`、`pendingTaskEvents`、`getSessionTask`、`applyTaskStatus` 和 `task:status` listener。`applySnapshot` 首先查询 `isSessionActive`，统一拒绝关闭后的迟到快照。

### 9.2 Process store 保留

- `snapshots`；
- `sortMode`；
- top-5 派生逻辑；
- `process:snapshot` listener；
- `fetchSnapshot`。

移除：`tasks`、`sessionTaskMap`、`pendingTaskEvents`、`sessionEpochs`、`ignoredTaskIds`、`closedSessions`、`startTokens`、`getSessionTask`、`applyTaskStatus` 和 `task:status` listener。快照有效性改为查询共享 module。

### 9.3 HomePage

- 初始化 `longTaskProjection.initListener()` 一次；
- Monitoring / Process listener 只监听各自快照；
- `monitorTask` 与 `processTask` 改用 `useLongTask`；
- `ServerStatusPanel` props 与展示逻辑保持不变。

## 10. TDD 与测试迁移

严格按 red → green → refactor 实施。

### 10.1 Rust contract 测试先失败

1. `TaskStatusEvent` 序列化必须包含 camelCase 的 `taskId`、`taskType`、`sessionId`、`status`、`error`。
2. Monitoring 与 Process runtime 的 Pending、Running、Done、Failed 路径均携带正确 type/session。
3. `stop_session` 补发的终态事件仍携带原 task 的 type/session。

### 10.2 LongTaskProjection interface 测试

1. Monitoring 事件先于 invoke 返回，Running 后 Failed，关联后结果为 Failed。
2. Process 事件不会进入 Monitoring scope，反之亦然。
3. 无 active Session 或无 in-flight start 的未知事件不进入缓存。
4. start invoke 失败不留下 in-flight、task 或 pending event。
5. close 发生在 invoke 返回前时，迟到结果与后续事件均不能重建 projection。
6. 同一 scope 的并发 start 只调用一次 request，并返回同一结果。
7. 新 start 期间旧 task 的迟到事件不能覆盖新 task。
8. stop 成功解除关联；stop 失败保留关联。
9. invalidate 只清理目标 Session，其他 Session 与两种 task type 不受影响。
10. listener cleanup 后不再接收事件。

这些测试只通过 module interface 和 React hook 的可观察结果验证，不读取内部 token、Map 或 Promise registry。

### 10.3 Adapter 与集成测试

- Monitor store：保留网卡、趋势和快照测试；新增 inactive Session 拒绝迟到快照。
- Process store：保留排序、top-5 和快照测试；删除已迁入共享 interface 的 task race 测试。
- Session store：覆盖 Session 激活、关闭时统一失效，以及“等待 Monitoring start 时关闭，不再发起 Process start”。
- HomePage integration：验证只注册一个 `task:status` listener，状态仍传给 `ServerStatusPanel`。
- 删除两个 adapter 中等价的关联实现测试，不在共享 interface 测试之上重复一层。

## 11. 实施顺序

1. 先写 Rust event contract 的失败测试，再补 `taskType` / `sessionId`。
2. 写 `long-task` interface 的失败测试，实现最小内部 store 与唯一 listener。
3. 迁移 Monitor adapter，删除其 task Map 与 listener。
4. 迁移 Process adapter，删除 epoch、ignored ID、closed Session 和 start token。
5. SessionStore 接入 activate / invalidate，HomePage 接入 listener 与 hook。
6. 增加两类迟到快照测试，删除重复旧测试。
7. 运行 frontend 单测、TypeScript build、`cargo fmt` 与 Rust 测试。

## 12. 验收标准

- 前端代码中只有 `long-task.ts` 监听 `task:status`。
- `TaskStatusEvent` 的 Rust / TS 模型均包含 `taskType` 与必填 `sessionId`。
- Monitor / Process store 不再持有 task Map、pending event、epoch、ignored ID、closed Session 或 start token。
- 每个 `(taskType, sessionId)` 最多有一个当前 task 和一个 in-flight start。
- 未知事件只有在对应 scope 正在 start 时可暂存，start 完成、失败或 Session 关闭后缓存归零。
- Session 关闭后，迟到 task 结果、task 事件、Monitoring 快照和 Process 快照均不能重建 projection。
- Terminal tab 关闭仍只请求一次 `close_session`，不重复发送采样 stop。
- `ServerStatusPanel` 的任务状态与结构化错误展示无回归。
- 新行为具备成功、失败和竞态测试，完整 frontend / Rust 测试通过。

## 13. 被拒绝的方案

### 13.1 只给两个 store 增加 taskType 过滤

事件串库会减少，但 start/event race、teardown invalidation 和缓存规则仍复制两份，下一次修复仍会漂移。删除测试失败。

### 13.2 只移动现有 Map，不修改事件 contract

共享缓存仍无法判断未知 taskId 属于哪个 scope，也无法在 Session 关闭后立即按归属清理。它只是把歧义集中起来，不是消除歧义。

### 13.3 taskId 前缀约定

当前 taskId 是 UUID，前缀不是正式 contract。让 React 解析 taskId 违反 view-only frontend 和 typed structured event 原则。

### 13.4 通用长任务框架或 task registry 插件

当前只有 Monitoring 与 Process sampling 共享这套状态机和事件。SFTP 有独立的进度、取消和发布语义；为未来 task kind 注册工厂、reducer 或插件是 YAGNI。

### 13.5 合并 Monitor 与 Process store

两者的快照、展示状态和演进节奏不同。合并会形成前端 god store，并削弱 ADR-0001 保留的领域独立性。

## 14. ADR 影响

本设计不改变 ADR-0001：Monitoring 与 Process sampling 的 worker、脚本、解析、快照和失败语义仍独立；共享的只是前端任务生命周期 projection。

本设计不改变 ADR-0002：Runtime Session 仍由 terminal tab 充当视图锚点，关闭时只触发后端统一 teardown；LongTaskProjection 只在前端同步失效视图状态，不拥有连接。

本次无需新增 ADR。事件 payload 增加归属字段属于对既有 typed event contract 的补全，不改变系统级生命周期决策。
