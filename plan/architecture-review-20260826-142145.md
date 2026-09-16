# Architecture review — Titan

Date: 2026-08-26  
Scope: recent hot spots in Runtime Session, tab views, Monitoring, and process sampling.

## 1. Deepen sampling-task runtime

**Recommendation strength:** Strong  
**Files:** `src-tauri/src/core/monitor_service.rs`, `process_service.rs`, `monitor_worker.rs`, `process_worker.rs`, and matching tests.

**Problem:** Monitoring and process sampling reimplement credential loading, Pending/Running/terminal transitions, worker panic handling, live-task snapshot commit, emission failure, per-Session stop, and late-result rejection. Their behavior has drifted: process sampling guards teardown/start races with `closed_sessions`; Monitoring does not.

**Solution:** Put shared task-state and worker-lifecycle implementation behind one seam. Monitoring and process collection remain separate adapters with independent scripts, parsing, baselines, errors, and cadence policy. No concrete interface is proposed yet.

**Benefits:**

- locality: races and legal transitions live in one module
- leverage: both adapters receive the same hardened behavior
- tests exercise lifecycle through one interface

**Before / after:** Before, two modules each contain the same task runtime and differ at the teardown guard. After, Monitoring and process sampling remain separate adapters above one deep sampling-task runtime module.

**Deletion test:** Strong pass. Deleting the deep module would recreate the same nontrivial lifecycle implementation in both callers—the current code already demonstrates that spread.

**ADR:** ADR-0001 stays intact only if the domain loops remain independent; this must not become the rejected super worker.

## 2. Deepen long-task projection

**Recommendation strength:** Strong  
**Files:** `src/stores/monitor.ts`, `src/stores/process.ts`, `src/pages/HomePage.tsx`, `src/types/monitor.ts`, task status event models, and tests.

**Problem:** Both frontend adapters consume every `task:status` event, buffer unknown task IDs, and independently implement task association. Process sampling has epochs, ignored IDs, closed Sessions, and start tokens; Monitoring does not. Because the event lacks task kind and Runtime Session identity, each store can retain the other adapter's unknown events.

**Solution:** Deepen a shared frontend long-task projection module at the existing event seam. Keep domain snapshots and presentation state in their adapters; concentrate task correlation, invoke/event races, and teardown invalidation. No concrete interface is proposed yet.

**Benefits:**

- locality: one task correlation and invalidation rule
- leverage: fixes apply to both adapters
- interface becomes the shared caller/test surface

**Before / after:** Before, each projection exposes task maps, buffers, epochs, and ignored IDs alongside domain state. After, both adapters cross a small task projection interface backed by a deep correlation and lifecycle implementation.

**Deletion test:** Strong pass. Deleting the deep module would reproduce the same buffering, association, epoch, ignored-ID, and teardown logic in every task-aware store.

**ADR:** No conflict; ADR-0001's independent backend modules remain independent.

## 3. Deepen Runtime Session ownership

**Recommendation strength:** Worth exploring  
**Files:** `src-tauri/src/core/session_manager.rs`, `src-tauri/src/lib.rs`, Monitoring/process/File Transfer/shared-exec/host-identity modules, and tests.

**Problem:** `SessionManager` construction exposes a hidden correctness rule: both sampling adapters and teardown must share the same exec registry instance. Production and tests repeat this wiring. Opening clones six cleanup dependencies into the terminal-exit closure; common cleanup takes eight parameters and exposes teardown order.

**Solution:** Keep ownership, aliasing invariants, idempotence, and teardown orchestration behind one deeper Runtime Session seam. Terminal, File Transfer, Monitoring, process sampling, trust state, and shared exec stay distinct adapters. No concrete interface is proposed yet.

**Benefits:**

- locality: ownership and cleanup order become implementation
- leverage: explicit close, terminal exit, and app exit use one seam
- tests stop reconstructing production wiring

**Before / after:** Before, app assembly and SessionManager callers must know the dependency graph and registry aliasing. After, all exit paths cross a small Runtime Session ownership interface whose implementation coordinates the adapters.

**Deletion test:** Pass. Removing the existing cleanup concentration spreads teardown across three callers; deepening it would also remove dependency-graph knowledge from the interface.

**ADR:** Reinforces ADR-0001 and ADR-0002: Runtime Session lifetime belongs to SessionManager, never a tab.

## 4. Deepen the tab-view module

**Recommendation strength:** Worth exploring  
**Files:** `src/types/tab.ts`, `src/stores/session.ts`, `src/pages/HomePage.tsx`, `TerminalTabs.tsx`, `TerminalPane.tsx`, `ProcessTabPane.tsx`, and tests.

**Problem:** The current tab module is a union, a misleading `TerminalTab` name that also represents process tabs, and two ID helpers. Creation, lifecycle role, labels, active fallback, and view selection leak into four callers.

**Solution:** Concentrate the existing terminal-tab and process-tab behavior in a deep tab-view module while preserving the session anchor rule. Do not add a plugin registry or hypothetical third view. No concrete interface is proposed yet.

**Benefits:**

- locality: lifecycle and presentation follow each real tab kind
- leverage: tab strip, selection, and tests use one interface
- terminal-anchor tests stop coordinating raw IDs and maps

**Before / after:** Before, a shallow type file names data while behavior spreads through the Session store and React callers. After, terminal and process adapters sit behind a deep module that owns identity, lifecycle role, display projection, and selection behavior.

**Deletion test:** The current file fails; deleting it only inlines helpers and a type. A deepened module would pass because deletion would spread real behavior back across four callers.

**ADR:** Completes ADR-0002. Background Runtime Session survival remains out of scope.

## Top recommendation

**Deepen sampling-task runtime first.** Two production adapters already duplicate a nontrivial lifecycle implementation and have drifted. One deep seam offers the highest immediate locality and leverage without reopening either ADR.

## Rejected as speculative / YAGNI

- Merging Monitoring and process scripts/parsing: contradicts ADR-0001 and combines genuinely different implementations.
- Generalizing thin command adapters: deletion moves a few translation lines and concentrates no meaningful complexity.
- Moving Terminal or File Transfer into `SharedExecRegistry`: no demonstrated second need for their different connection modes.
- Adding a plugin registry for future tab kinds: terminal and process are real adapters; anything beyond them is hypothetical.
