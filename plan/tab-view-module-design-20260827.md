# Tab-view 深模块设计

- 日期：2026-08-27
- 对应问题：`.wiki/architecture-review-20260826-142145.md:69-88` 的问题 4
- 决策状态：设计提案，待按 TDD 实施
- 调研基线：Git `4b952f3`
- 证据范围：仓库内实现、测试、`CONTEXT.md`、ADR、构建配置；行号以本次调研时为准

## 1. 结论

把当前 `src/types/tab.ts` 的浅类型文件替换为 `src/stores/tab-view.ts`：一个无 I/O 的 tab-view module，通过两个函数构成 external seam：

1. `transitionTabViews`：统一身份、创建、唯一性、激活校验、关闭意图、关闭回退和 Session 移除。
2. `projectTabViews`：统一标签栏标题/状态、生命周期角色、活动 Session 和内容选择，并给常驻终端视图提供投影。

Session store 仍拥有 Runtime Session 的 invoke、teardown 与跨 store 清理；`TerminalPane` 和 `ProcessTabPane` 仍是两种明确的 React adapter。这里没有远程或可替换依赖，因此不新增 port、clock adapter、renderer registry 或第三种 tab。

该 seam 的 depth 来自：调用者只学习“提交动作”和“消费投影”，其后隐藏两类 tab 的全部不变量和转换。删除该 module 会把当前的 ID、生命周期、回退、标题与内容选择重新散回 Session store、HomePage 和两个视图，因而通过 deletion test。

## 2. 目标与非目标

### 2.1 目标

- 延续 ADR-0002：一个 Runtime Session 恰有一个 terminal tab，且它是 session anchor；process tab 只是引用 Session 的纯视图（`docs/adr/0002-tab-view-model.md:15-22`）。
- 用 `TabView` 替换会同时表示 terminal/process 的误导名称 `TerminalTab`（现定义见 `src/types/tab.ts:9-17`）。
- 将确定性 ID、创建/去重、激活合法性、关闭效果、活动回退、Session 级移除、标签标题/状态、内容选择集中到一个 module。
- 保持 Map 插入顺序对应标签栏顺序，并保持 process tab 关闭后重开时追加到末尾的现状。
- 切到 process tab 时保持所有 `XtermView` 挂载，避免流式终端数据丢失。
- 让新 module 的 interface 同时成为调用者和单元测试的 test surface。

### 2.2 非目标

- 不增加 plugin registry、renderer registry、注册钩子或第三种 tab；仓库只有 terminal/process 两种真实需求（`.wiki/architecture-review-20260826-142145.md:94-99`）。
- 不实现 Session 脱离 terminal tab 后后台存活、会话恢复或后台保活 UI；ADR 已明确排除（`docs/adr/0002-tab-view-model.md:22`）。
- 不改变 `close_session` 的后端语义、SessionManager 所有权或 teardown 顺序。
- 不把 process 筛选、排序、表格列等内容逻辑搬进 tab-view module；这些仍属于 `ProcessTabPane`（`src/components/process/ProcessTabPane.tsx:13-50`）。
- 不把连接阶段、主机身份确认、xterm 输入/resize 等终端内容逻辑搬入 tab-view module。
- 不增加依赖。项目已有 TypeScript strict、Zustand、React 19 与 Vitest，足够完成纯状态转换与测试（`package.json:5-17,19-45`；`tsconfig.json:20-27`；`vitest.config.ts:16-20`）。

## 3. 现状证据与调用链

### 3.1 当前 module 很浅

`src/types/tab.ts:7-26` 只暴露：

- `TabType = 'terminal' | 'process'`；
- 一个对两种类型都使用相同字段的 `TerminalTab`；
- `terminalTabId`、`processTabId` 两个字符串 helper。

这个 interface 没有保护 `type`、`tabId`、`sessionId` 的一致性。例如结构类型允许 `{ type: 'terminal', tabId: 'process:s2', sessionId: 's1' }`。它也没有承载创建、选择、关闭或展示行为。删除文件只需把 union 和两行模板字符串内联，当前 depth 接近零。

### 3.2 行为分散位置

| 行为 | 当前证据 | 泄漏结果 |
|---|---|---|
| terminal tab 创建 | `useSessionStore.openSession` 在 `src/stores/session.ts:144-167` 手写对象并激活 | Session 打开流程知道 tab ID、kind、时间与激活规则 |
| process tab 创建/去重 | `useSessionStore.openProcessTab` 在 `src/stores/session.ts:219-229` 再写一份构造逻辑 | 两个真实 kind 的创建规则不在同一实现 |
| Session 级移除 | `removeSessionProjection` 在 `src/stores/session.ts:116-138` 扫描 tab、删除并决定 active | 引用完整性与活动回退混在 Session teardown 投影中 |
| tab 关闭语义 | `closeTab` 在 `src/stores/session.ts:232-249` 判定 anchor/纯视图并决定回退 | lifecycle role 只存在于条件分支和注释中 |
| 激活 | `setActiveTab` 在 `src/stores/session.ts:214-217` 无条件写入字符串 | 调用者可制造不存在的活动 tab |
| 标签标题 | `TerminalTabs` 在 `src/components/terminal/TerminalTabs.tsx:37-49` 查 Session、拼接标题并映射状态 | 展示规则与 tab kind 判断泄漏到 React adapter |
| terminal 选择 | `TerminalPane` 在 `src/components/terminal/TerminalPane.tsx:34-74` 过滤 kind、查 Session、判断 active | 视图 adapter 重复理解 tab/session 关系 |
| 全局活动 Session | `HomePage` 在 `src/pages/HomePage.tsx:52-62` 从 raw Map 和 active ID 派生 | Monitoring、process、SFTP 全部依赖页面手写派生正确 |
| 内容选择 | `HomePage` 在 `src/pages/HomePage.tsx:241-261` 直接检查 `activeTab.type` | 页面知道每种 kind 该渲染哪个视图 |
| process 入口 | `ProcessSummaryPanel` 只发出 `onOpenProcess`（`src/components/status/ProcessSummaryPanel.tsx:28-48`），经 `ServerStatusPanel`（`src/components/status/ServerStatusPanel.tsx:18-24,173-177`）和 HomePage（`src/pages/HomePage.tsx:214-235`）到 store | 此调用链应继续只表达用户意图，不学习创建细节 |

### 3.3 当前已有的正确行为

以下行为已有测试，迁移必须保持：

- Session 打开后建立 terminal anchor 并激活，多个 Session 按打开顺序排列：`src/test/stores.test.ts:197-224`。
- 关闭 terminal anchor 调用 `close_session`，清理 Session/tab；关闭后台 anchor 不改变当前活动 tab：`src/test/stores.test.ts:226-262`。
- 关闭未知 tab 是无操作：`src/test/stores.test.ts:264-270`。
- process tab 重复打开复用同一 ID；关闭不停止采样、不删除缓存，并回到同 Session terminal anchor：`src/test/stores.test.ts:284-304`。
- 后端已经 teardown 或 `close_session` 返回 `SessionNotFound` 时，前端仍在 `finally` 清理投影：`src/stores/session.ts:186-201`，回归测试见 `src/test/stores.test.ts:489-533`。
- 标签栏按 tab ID 激活/关闭并展示 Session 状态：`src/test/components.test.tsx:159-172`。
- 多个 terminal view 常驻、只显示活动 terminal：`src/components/terminal/TerminalPane.tsx:34-74`，测试见 `src/test/components.test.tsx:174-181`。
- process tab 从 top-5 打开、关闭后保留缓存快照：`src/test/homepage.integration.test.tsx:110-123`。
- process 内容本身支持过滤、排序和无快照空态：`src/test/process-tab.test.tsx:17-44`；这些测试不应因 tab module 重构而变化。

### 3.4 已识别的失败模式

1. **非法或失效的 active ID 会留下空白内容区。** `setActiveTab` 不检查 ID 是否存在（`src/stores/session.ts:214-217`）；移除活动 Session 也会无条件把 active 置空，即使其他 tab 仍存在（`src/stores/session.ts:127-136`）。HomePage 随后把活动视图解析为 `null`（`src/pages/HomePage.tsx:53-55`），但只要仍有 tabs，`TerminalPane` 不显示空态且全部 terminal 都隐藏（`src/components/terminal/TerminalPane.tsx:37-45,53-55`）。
2. **孤儿 tab 被静默掩盖。** `TerminalTabs` 遇到缺 Session 的 tab 直接 `return null`（`src/components/terminal/TerminalTabs.tsx:37-40`）；HomePage 仍按 raw `tabs.length` 决定显示标签栏（`src/pages/HomePage.tsx:241-244`）。状态不变量只能靠每个调用者记住。
3. **kind/ID/Session 可互相矛盾。** 当前开放结构类型和两个独立 ID helper 不校验组合（`src/types/tab.ts:7-26`），错误只会在不同 React 分支中以空白或错视图表现。
4. **切到 process tab 会卸载所有 xterm。** HomePage 使用二选一渲染 `ProcessTabPane` 或 `TerminalPane`（`src/pages/HomePage.tsx:246-254`），与 `TerminalPane`“常驻终端实例”的承诺相冲突。`XtermView` 卸载会移除 `terminal:data` listener 并 dispose terminal（`src/components/terminal/XtermView.tsx:63-125`）；后端持续把终端读取结果作为一次性事件发出（`src-tauri/src/core/terminal_service.rs:417-431`），没有前端 listener 时的输出无法回放。当前测试只验证 terminal tab 之间切换保持挂载，没有覆盖 process tab 切换。
5. **重复关闭 anchor 可产生冗余 invoke。** `closeTab` 在 await 前不标记正在关闭（`src/stores/session.ts:232-240`），快速重复操作可以重复请求 `close_session`。这违反“无冗余 invoke”的性能约束，也让第二次请求更容易得到 `SessionNotFound`。
6. **测试经常手组 raw Map。** fixture 直接构造 `TerminalTab`（`src/test/fixtures.ts:56-64`），store 和 HomePage 测试直接协调 `tabs`/`activeTabId`（例如 `src/test/stores.test.ts:226-304`、`src/test/homepage.integration.test.tsx:125-154`）。测试在验证 implementation shape，而不是从统一 interface 验证行为。

## 4. 领域不变量

这些不变量来自 ADR-0002 与 `CONTEXT.md` 的领域语言：terminal tab 定义见 `CONTEXT.md:75-77`，process tab 见 `CONTEXT.md:79-81`，session anchor 见 `CONTEXT.md:83-85`。

1. **Session ≠ UI。** TabView 只引用 `sessionId`，不持有连接、任务或快照。
2. **唯一 anchor。** 每个存在前端投影的 Runtime Session 恰有一个 terminal TabView；ID 由 `terminal + sessionId` 确定。
3. **唯一 process view。** 每个 Session 至多一个 process TabView；重复打开只激活已有视图。
4. **引用完整性。** 每个 TabView 必须引用存在的 Session；Session 投影移除时，同步移除其全部 TabView。
5. **活动完整性。** 有合法 TabView 时 `activeId` 必定指向其中一个；仅在没有合法 TabView 时为 `null`。未知 ID 激活是无操作。
6. **顺序稳定。** `byId` 的 Map 插入顺序就是 tab strip 顺序；激活不重排，重复打开不重排；process 关闭后重开追加到末尾。
7. **关闭角色固定。** terminal 是 `session-anchor`：关闭产生一次 `close-session` effect；process 是 `reference`：关闭只删除自身。
8. **关闭回退固定。** 关闭活动 process 后回到同 Session 的 terminal anchor；关闭后台 process 不改变 active；移除活动 Session 后选择原活动项右侧第一个仍存活的 tab，右侧没有则选择左侧最后一个，全部移除才回到 `null`。这修复当前仍有 tab 却显示空白内容区的缺口。
9. **teardown 最终清理。** anchor 的 close effect 无论成功或失败，均由 Session store 现有 `closeSession(...).finally(removeSessionProjection)` 完成 Session 与 TabView 投影清理。
10. **终端接收连续。** 只要 Session 投影存在，其 `XtermView` 就保持挂载；active 只控制显隐和交互焦点，process 内容不得替换整个 `TerminalPane` 树。
11. **毫秒时间戳。** `createdAt` 由调用方在动作中显式传入 Unix 毫秒值，延续项目 JSON 模型约定；module 内不创建 clock adapter。

## 5. 推荐 interface（TypeScript 草案）

目标文件：`src/stores/tab-view.ts`。实施完成后删除 `src/types/tab.ts`，不要再保留一层 re-export。

```ts
import type { Locale } from '@/i18n';
import type { SessionInfo } from '@/types/session';

export type TabKind = 'terminal' | 'process';
export type TabId = `${TabKind}:${string}`;
export type TabStatusTone = 'connected' | 'connecting' | 'error' | 'offline';

export type TabView =
  | Readonly<{
    id: `terminal:${string}`;
    kind: 'terminal';
    sessionId: string;
    createdAt: number;
  }>
  | Readonly<{
    id: `process:${string}`;
    kind: 'process';
    sessionId: string;
    createdAt: number;
  }>;

export interface TabViewState {
  readonly byId: ReadonlyMap<TabId, TabView>;
  readonly activeId: TabId | null;
  /** 正在执行 anchor close effect 的 Session；阻止重复 close_session。 */
  readonly closingSessionIds: ReadonlySet<string>;
}

export type TabViewAction =
  | { type: 'session-opened'; sessionId: string; createdAt: number }
  | { type: 'process-opened'; sessionId: string; createdAt: number }
  | { type: 'activated'; tabId: TabId }
  | { type: 'close-requested'; tabId: TabId }
  | { type: 'session-removed'; sessionId: string };

export type TabViewEffect =
  | { type: 'close-session'; sessionId: string };

export interface TabViewTransition {
  readonly state: TabViewState;
  readonly effect: TabViewEffect | null;
}

export interface TabStripItem {
  readonly id: TabId;
  readonly label: string;
  readonly statusTone: TabStatusTone;
  readonly active: boolean;
}

export interface TerminalViewport {
  readonly tabId: TabId;
  readonly session: SessionInfo;
  readonly active: boolean;
}

export type ActiveTabView =
  | { readonly kind: 'empty' }
  | { readonly kind: 'terminal'; readonly tabId: TabId; readonly sessionId: string }
  | { readonly kind: 'process'; readonly tabId: TabId; readonly sessionId: string };

export interface TabViewProjection {
  readonly strip: readonly TabStripItem[];
  /** 所有 terminal viewport；process 激活时仍返回，只把 active 置为 false。 */
  readonly terminals: readonly TerminalViewport[];
  readonly active: ActiveTabView;
  readonly activeSessionId: string | null;
}

export const emptyTabViewState: TabViewState;

/** 应用一次标签动作，返回新状态及至多一个由 Session store 执行的 effect。 */
export function transitionTabViews(
  state: TabViewState,
  sessions: ReadonlyMap<string, SessionInfo>,
  action: TabViewAction,
): TabViewTransition;

/** 生成标签栏和内容区所需的完整只读投影；不产生副作用。 */
export function projectTabViews(
  state: TabViewState,
  sessions: ReadonlyMap<string, SessionInfo>,
  locale: Locale,
): TabViewProjection;
```

### 5.1 为什么只有两个函数

- `transitionTabViews` 是行为 interface：调用者表达意图，不再学习每种 kind 的 ID、角色、去重和回退算法。
- `projectTabViews` 是读取 interface：React adapter 不再各自解释 raw Map、Session 引用、标签标题和活动内容。
- tab strip 只得到渲染所需的 ID、标题、状态色和 active；kind、Session 与 lifecycle role 不向它泄漏。
- `createdAt` 作为动作数据传入，使用现有 `Date.now()`；只有一个生产 clock，没有第二个真实 adapter，不创建 clock port。
- React renderer 仍只有 terminal/process 两个明确分支；没有两个实现需要满足同一可替换 interface，因此不创建 renderer port。

## 6. 职责归属

| Module / adapter | 迁移后职责 | 明确不负责 |
|---|---|---|
| `src/stores/tab-view.ts` | TabView 状态、身份、顺序、合法转换、lifecycle role、close effect、活动回退、标题/状态/内容投影 | Tauri invoke、Session teardown、xterm、process 表格 |
| `src/stores/session.ts` | Runtime Session I/O 与权威投影；把 Session 生命周期事件提交给 tab-view；执行 `close-session` effect；跨 monitor/process/SFTP 清理 | tab ID 拼接、kind 分支、process 回退、标签标题 |
| `HomePage` | 订阅 store、调用 `projectTabViews`、组合 terminal/process adapter 与 SFTP/监控 | 从 raw Map 派生 active Session，解释 lifecycle role |
| `TerminalTabs` | 渲染 `projection.strip`，上报 activate/close 用户意图 | 查 Session、拼标题、映射 SessionStatus、过滤孤儿 |
| `TerminalPane` | 持有所有 `projection.terminals` 的常驻 xterm 与连接覆盖层；按 `active` 显隐 | 过滤 tab kind、查 Session、决定内容类型 |
| `ProcessTabPane` | 当前 Session 的进程筛选、排序、表格与空态 | tab 创建、关闭、回退、采样生命周期 |

这提高 locality：tab 规则只在 `tab-view.ts` 修改和验证；也提高 leverage：Session store、HomePage、tab strip、terminal pane 和测试共享同一行为/读取 interface。

## 7. 关键算法

### 7.1 ID 与创建

- 由 module 内部私有 `idOf(kind, sessionId)` 生成 ID；调用者不再导入 `terminalTabId`/`processTabId`。
- 不解析 ID 来恢复 kind/sessionId；状态中的判别字段是权威值，ID 只用于稳定索引和 React key。
- `session-opened` 仅在 `sessions` 已含该 Session 时创建 terminal；若确定性 ID 已存在，只激活既有 anchor，不覆盖 `createdAt`，不改变插入顺序。
- `process-opened` 要求 Session 与其 terminal anchor 都存在。已有 process 时只激活；否则追加新 TabView 并激活。

### 7.2 激活

- `activated` 仅在 `byId.has(tabId)` 且引用 Session 仍存在时更新 `activeId`。
- 对 stale click、重复事件或未知 ID 返回原状态，`effect = null`。
- 不允许页面通过任意字符串把状态推入非法 active ID。

### 7.3 关闭

- 未知 tab：原状态、无 effect。
- terminal：若 Session 已在 `closingSessionIds` 中则无操作；否则先把 Session 加入集合，返回唯一 `close-session` effect，暂不局部删除 tab。
- Session store 收到 effect 后调用现有 `closeSession(sessionId)`。其 `finally` 中提交 `session-removed`，因此后端成功、`SessionNotFound` 或其他错误都得到同样的本地最终状态。
- process：立即删除自身；若它是 active，则选择同 Session terminal anchor，否则保持 active 不变；不产生 effect，不触碰 process snapshot/任务。

### 7.4 Session 移除

- 单次遍历 `byId`，删除 `sessionId` 匹配的 terminal/process TabView，并从 `closingSessionIds` 删除该 Session。
- 若 active 属于被删集合，按删除前的插入顺序选择其右侧第一个仍存活的 tab；右侧没有则选择左侧最后一个；没有剩余 tab 才置 `null`。若 active 不属于被删集合则保持不变。
- 当前每 Session 最多两个 tab，O(n) 扫描简单且有界；不增加按 Session 的第二索引。若未来实测 tab 数量使扫描成为瓶颈，再增加索引。

### 7.5 展示投影与常驻 terminal

- 按 `byId` 插入顺序遍历；缺 Session 的孤儿项防御性跳过，且不能成为 `active`。正常写路径由转换不变量保证不会产生孤儿。
- terminal label 为 `username@host`；process label 为本地化“进程 · username@host”。SessionStatus 到 `statusTone` 的映射从 `TerminalTabs.statusDot`（`src/components/terminal/TerminalTabs.tsx:18-23`）迁入投影。
- `terminals` 始终包含全部合法 terminal，只有活动 terminal 的 `active = true`；活动 process 时全部为 false。
- HomePage 始终挂载 `TerminalPane`，只隐藏其外层；活动 process 时额外挂载 `ProcessTabPane`。切回 terminal 时 `active` 变化触发 `XtermView` 现有 fit 逻辑（`src/components/terminal/XtermView.tsx:127-129`），不重建 terminal 或 listener。

## 8. 错误与边界处理

| 场景 | 结果 |
|---|---|
| 打开未知 Session 的 process | 无操作；不创建孤儿 tab |
| 激活未知/已关闭 tab | 无操作；保持已有合法 active |
| 关闭未知 tab | 无操作；不 invoke |
| 重复打开 process | 激活既有 tab；不改变顺序或 `createdAt` |
| 重复关闭 terminal | 第一次产生 effect；后续因 `closingSessionIds` 无 effect |
| `close_session` 成功 | `finally` 提交 `session-removed`，清理全部关联 tab |
| `close_session` 返回 `SessionNotFound`/其他错误 | 记录现有诊断，仍提交 `session-removed`；标签可关闭的现有保证不变 |
| 移除后台 Session | 删除其 tabs，保留另一 Session 的 active |
| 移除活动 Session | 优先激活原位置右侧的存活 tab，其次左侧；无剩余 tab 才显示空态 |
| 投影遇到孤儿 tab | 不渲染、不选中；转换层的测试负责证明正常路径不产生它 |
| process 无缓存快照 | 仍打开 process view，沿用 `ProcessTabPane` 的空表格语义 |
| process 激活期间收到 terminal data | terminal listener 仍挂载，数据写入隐藏的 xterm；切回时可见 |

不新增可恢复错误类型：这些动作来自同一进程内的 UI 事件，stale 事件采用幂等无操作即可。Tauri trust boundary 的错误处理继续由 Session store 负责。

## 9. 迁移步骤（TDD）

1. **先写失败的 interface 测试。** 新增 `src/test/tab-view.test.ts`，只通过 `transitionTabViews`/`projectTabViews` 验证第 4 节全部不变量；不得直接改 Map 断言内部中间步骤。
2. **实现纯 module。** 新增 `src/stores/tab-view.ts`，使用标准 `Map`/`Set` 和现有 `translate`；不引入依赖。此步先让新单测通过。
3. **迁移 Session store 状态。** 用单个 `tabViews: TabViewState` 替代并列的 `tabs`/`activeTabId`；`openSession`、`openProcessTab`、`setActiveTab`、`closeTab`、`removeSessionProjection` 改为提交动作。`closeTab` 只执行 transition 返回的 effect，Session I/O 仍在原 module。
4. **迁移读取 adapter。** HomePage 订阅 `tabViews` 与 locale 后只调用一次 `projectTabViews`；Monitoring、process、SFTP 统一消费 `projection.activeSessionId`。`TerminalTabs` 改收 `strip`，`TerminalPane` 改收 `terminals`。
5. **保持 terminal 常驻。** HomePage 不再用 process/terminal 二选一替换整棵树；始终挂载 TerminalPane，活动 process 时隐藏 terminal surface 并渲染 ProcessTabPane。
6. **替换测试，不叠加测试。** 将 `src/test/stores.test.ts:207-304` 中属于纯 tab 转换的断言迁到新 interface 测试；store 文件只保留“close effect 确实 invoke 后端且 finally 清理”的 integration 测试。fixture 改为通过 module 动作建立状态，删除 `makeTerminalTab`。
7. **补页面回归。** 在 `src/test/homepage.integration.test.tsx` 增加“打开/关闭 process tab 不卸载已挂载 XtermView，切回仍是同一实例/仍接收数据”的测试；保留 `src/test/homepage.integration.test.tsx:110-123` 的缓存快照场景。
8. **删除旧浅层。** 删除 `src/types/tab.ts` 和旧 helper import；将 `AGENTS.md:26` 的模型名从 `TerminalTab` 更新为 `TabView`。ADR 的历史背景无需改写。
9. **验证。** 依次运行定向 Vitest、完整 `pnpm test`、`pnpm build`；构建包含 strict TS 检查（`package.json:12-16`）。

## 10. 测试计划

### 10.1 `src/test/tab-view.test.ts`：interface 单元测试

- `session-opened`：创建唯一 terminal anchor、确定性 ID、激活、保持插入顺序。
- 重复 `session-opened`：不重复、不刷新 `createdAt`、不重排。
- `process-opened`：成功路径；未知 Session/缺 anchor 的失败路径；重复打开边界。
- `activated`：合法切换；未知 ID/stale click 无操作。
- `close-requested` terminal：只返回一次 `close-session` effect，未收到 `session-removed` 前不提前破坏引用完整性。
- `close-requested` process：活动时回 anchor；后台关闭保持 active；不产生 effect。
- `session-removed`：同 Session 两种 tab 一次删除；活动/后台两种路径；右侧/左侧/空态三种回退；清理 closing 标记。
- `projectTabViews`：插入顺序、两种 label、四种 status tone、active Session 与 active content。
- 防御性孤儿：strip/terminals 不输出孤儿，active 返回 `empty`。

### 10.2 Session store integration

- `close-session` effect 恰好一次调用 `close_session`。
- 后端成功、`SessionNotFound`、其他错误三条路径均最终提交 `session-removed` 并清理 monitor/process/SFTP 投影。
- process close 不 invoke、不清缓存、不停止 task。

### 10.3 React integration

- tab strip 只消费 projection，仍有正确 label、status tone、激活和关闭回调。
- 两个 terminal 切换时实例保持挂载（保留 `src/test/components.test.tsx:174-181` 的行为）。
- terminal → process → terminal 全链路中 XtermView 不 unmount/dispose，隐藏期间仍保留 listener；这是当前缺失的关键回归。
- active 为空时显示 EmptyState；正常 interface 不可制造“有 tabs 但 active 指向未知 ID”的空白页。
- process 表格测试 `src/test/process-tab.test.tsx` 原样通过，证明内容职责未被迁移。

### 10.4 不保留的测试

根据 replace-don't-layer 原则，删除直接断言 `tabs Map` 内部形状、手写 `TerminalTab` fixture、重复覆盖同一回退算法的旧测试。保留跨 seam 的 store/React integration，避免重构实现时测试跟着内部 Map 操作一起变。

## 11. 备选方案与取舍

### A. 推荐：Session store 内持有 `TabViewState`，纯转换 + 纯投影

- 优点：Session 与 tab 的关联更新仍可在同一个 Zustand `set` 中完成；外部 seam 小；无 I/O、无 adapter mock；测试快且稳定。
- 代价：Session store 仍是状态宿主，但不再拥有 tab 行为；这是刻意保留的 locality，避免跨 store 原子性问题。

### B. 仅把 helper 增加到 `src/types/tab.ts`

- 优点：diff 最小。
- 缺点：若 Session store/HomePage 仍直接协调 raw Map、激活和渲染，这只是给浅 module 叠 helper，删除后复杂度仍不会明显扩散，不能形成 deep module。拒绝。

### C. 新建独立 Zustand tab store

- 优点：表面上的所有权更独立。
- 缺点：Session 打开/移除与 tab 创建/移除跨两个 store，产生新的顺序 seam 和瞬时孤儿状态；测试还要重建跨 store 协调。当前没有第二个状态宿主需求。拒绝。

### D. React renderer registry / 每种 tab 一个注册 adapter

- 优点：假设未来很多 kind 时扩展入口统一。
- 缺点：当前只有 terminal/process 两种，第三种是推测；registry、通用 props 和注册生命周期比显式 union 分支更复杂。“一个 adapter 意味着假设 seam”，此处没有真实可替换实现。拒绝。

### E. 只修复 process 切换时的 Xterm 卸载

- 优点：可用极小 JSX diff 修掉数据丢失。
- 缺点：无法解决误导命名、非法 active、身份不一致、关闭角色与标题/选择规则散落；问题 4 的 locality/leverage 目标仍未达成。可作为紧急热修，但不是本设计的完成态。

## 12. 迁移影响

- `src/types/tab.ts`：删除；类型与行为移动到 `src/stores/tab-view.ts`。
- `src/stores/session.ts`：公开状态从 `tabs + activeTabId` 改为 `tabViews`；现有动作名可暂时保留以减小 UI diff，但实现只转发意图并执行 effect。
- `src/pages/HomePage.tsx`：不再展开 Map、解析 active tab 或决定标签标题；终端树改为常驻。
- `src/components/terminal/TerminalTabs.tsx`：Props 从 `tabs + sessions + activeTabId` 收敛为 `items: readonly TabStripItem[]` 与两个事件回调；`statusDot` 删除。
- `src/components/terminal/TerminalPane.tsx`：Props 从 raw tabs/sessions/active ID 收敛为 `terminals: readonly TerminalViewport[]`；连接/身份投影与终端操作 props 保持不变。
- `src/components/process/ProcessTabPane.tsx`：无需修改其内容 interface；仍接收当前 process snapshot。
- `src/test/fixtures.ts`：删除 `makeTerminalTab`；测试通过动作创建合法状态。
- `src/test/stores.test.ts`、`src/test/components.test.tsx`、`src/test/homepage.integration.test.tsx`：按第 9、10 节替换/保留。
- `src/components/status/ProcessSummaryPanel.tsx` 与 `ServerStatusPanel.tsx`：`onOpenProcess` 意图链不变，无需认识新类型。

## 13. 验收标准

1. 生产代码中不存在 `TerminalTab`、`terminalTabId`、`processTabId`，且没有调用者手写 TabView 对象。
2. 只有 `src/stores/tab-view.ts` 包含 kind 到 ID、lifecycle role、label、status tone、close fallback、active content 的规则。
3. 通过公开动作无法产生重复 terminal、重复 process、孤儿 tab 或未知 active ID。
4. 关闭 terminal 只发起一次 `close_session`；后端成功或失败都最终清理该 Session 的所有 tabs 和关联投影。
5. 关闭 process 不 invoke、不停止采样、不删除 process snapshot，并回到同 Session terminal。
6. tab strip 顺序与现状一致；激活/重复打开不重排，process 关闭重开追加到末尾。
7. 切换到 process tab 时现有 XtermView 不 unmount/dispose；隐藏期间到达的 `terminal:data` 在切回后仍可见。
8. HomePage、TerminalTabs、TerminalPane 不读取 raw TabView Map 来重做 kind/session/active 派生。
9. `src/test/tab-view.test.ts` 覆盖成功、失败、重复与 stale 边界；store/React integration 覆盖 effect 与常驻 terminal。
10. `pnpm test` 与 `pnpm build` 全部通过，无新增依赖、无 plugin registry、无第三种 tab、无后台 Session 存活语义。
