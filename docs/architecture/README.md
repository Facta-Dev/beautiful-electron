# beautiful-electron - Architecture Diagrams

Rendered with [Archify](https://github.com/tt-a1i/archify). Each entry is a standalone,
explorable HTML page (inline SVG, dark/light themes, live motion) paired with its source
JSON candidate and an SVG export. The set documents the Electron 45 + TypeScript
contract this repository teaches and enforces: the three trust zones - the main process,
the preload bridge and the sandboxed renderer - and the only two routes between them,
the window-free core with its adapters, application and domain layering, the
origin-checked IPC policy, the storage rules and the delivery mechanism: three
Agent Skills and the drop-in ESLint 9 flat config whose layer walls run in CI.

| Diagram | Type | What it shows | JSON | HTML | SVG |
|---|---|---|---|---|---|
| c4-containers | architecture | Container view: the three trust zones (main, preload, sandboxed renderer) plus the window-free core utility process, the Backend API and the secret store, with the Agent Skills, the ESLint drop-in and the CI gates framed as the delivery mechanism | [json](c4-containers.json) | [html](c4-containers.html) | [svg](c4-containers.svg) |
| services-slices | architecture | Module topology: the three processes with the core's adapters, application and domain layering, the `no-restricted-imports` walls between them, and the tests and scripts that prove the walls fire | [json](services-slices.architecture.json) | [html](services-slices.architecture.html) | [svg](services-slices.architecture.svg) |
| auth-algorithm | workflow | The IPC algorithm: the sender is checked before the payload is parsed, the core authorizes, the server decides, and a rejection is an error value, not a throw | [json](auth-algorithm.workflow.json) | [html](auth-algorithm.workflow.html) | [svg](auth-algorithm.workflow.svg) |
| outbox-algorithm | workflow | The async path adapted from a transactional outbox: the durable spool in the core, delivery and dedupe through the SDK, and the projection cache that is not the outbox | [json](outbox-algorithm.workflow.json) | [html](outbox-algorithm.workflow.html) | [svg](outbox-algorithm.workflow.svg) |
| auth-sequence | sequence | One typed RPC in time: the renderer page, the one preload bridge, Main's `ipc-pep` sender check and the core's use case, with the secret held behind the `SecretStorePort` so the page never receives a token | [json](auth-sequence.sequence.json) | [html](auth-sequence.sequence.html) | [svg](auth-sequence.sequence.svg) |
| outbox-sequence | sequence | The async path in time: the promise round-trip over the bridge and `ipc-pep` into the core use case, with realtime as a push, not a poll | [json](outbox-sequence.sequence.json) | [html](outbox-sequence.sequence.html) | [svg](outbox-sequence.sequence.svg) |
| database-dataflow | dataflow | Where state lives across Renderer, Preload, Main, Core and Stores: every layer runs where its dependencies live, secrets stay in the main-side stores, and nothing on the must-not-leak list reaches the page | [json](database-dataflow.dataflow.json) | [html](database-dataflow.dataflow.html) | [svg](database-dataflow.dataflow.svg) |
| runtime-lifecycle | lifecycle | The app lifecycle: `app.whenReady`, `createWindow()`, serving `rpc` over `app://`, `window-all-closed`, `app.quit()` and the macOS `activate` path - the window is the lifecycle unit | [json](runtime-lifecycle.lifecycle.json) | [html](runtime-lifecycle.lifecycle.html) | [svg](runtime-lifecycle.lifecycle.svg) |

The diagrams are conceptual and source-backed: every process, wall and edge traces to
this repository's [`README.md`](../../README.md#the-architecture-contract),
to [`skills/electron-best-practices/SKILL.md`](../../skills/electron-best-practices/SKILL.md)
and to [`lints/eslint.config.mjs`](../../lints/eslint.config.mjs). Two roles are adapted
for a desktop client and none is invented: **outbox** is the durable spool in the core
process (the desktop has what a browser lacks, so a local write really is spooled for
later delivery) and **database-dataflow** is per-process storage, with the core as the
system of record. The **auth** role is the sender check in `ipc-pep` and
the `SecretStorePort`; the backend remains the authority for every request.

## The trust zones

One diagram, kept as text so it diffs, greps and renders anywhere. It shows
the three trusts - the main process, the core utility process, and the
renderer - and the only two routes between them.

```text
+---------------------------------------------------------------------+
|  MAIN PROCESS  (trusted: full Node, filesystem, OS)                 |
|                                                                     |
|  +---------------------------+      +--------------------------------+
|  | main                      |      | core (utilityProcess.fork)     |
|  | windows, app:// protocol, |<-----| adapters -> application ->     |
|  | ipc-pep  ->  ipc-policy   | rpc  | domain (pure, no electron)     |
|  +------------+--------------+      +----------------^---------------+
|               |                                      |
+---------------|--------------------------------------|----------------+
                | typed envelope over ipcMain.handle   | postMessage
                | ("rpc"), sender checked first        | over parentPort
                v                                      +
+---------------------------------------------------------------------+
|  PRELOAD  (the only bridge)                                         |
|                                                                     |
|  contextBridge.exposeInMainWorld("hmd", { rpc, platform.info })     |
|  typed calls only: no ipcRenderer, no channel-string passthrough    |
+---------------------------------|-----------------------------------+
                                  | window.hmd.rpc(type, payload)
                                  v
+---------------------------------------------------------------------+
|  RENDERER  (untrusted content)                                      |
|                                                                     |
|  no nodeIntegration, no ipcRenderer, no node:*                      |
|  sandbox: true, contextIsolation: true, page from app:// not file:// |
|  views -> viewmodels (pure) -> the hmd bridge                       |
+---------------------------------------------------------------------+
```

What each zone may and may not do:

| Zone | May | May not |
|---|---|---|
| main | Window lifecycle, protocol, policy, forwarding to core | Business rules (they live in core's domain) |
| core | Adapters, SDK calls, secrets, storage, the domain | Import `electron`, touch the DOM |
| preload | Expose the typed bridge | Import anything of its own beyond `electron`'s bridge APIs |
| renderer | Render, bind viewmodels, call `window.hmd.rpc` | Import `electron`, `node:*`, `@/sdk`, hold `ipcRenderer`, receive a token |

The invariants the diagrams encode - a request is authenticated by sender
origin, authorized by the window and channel table, parsed by a schema, and
the page never receives a token - are pinned in
[`../../README.md`](../../README.md#the-architecture-contract) and detailed
in [`skills/electron-best-practices/SKILL.md`](../../skills/electron-best-practices/SKILL.md).

Authored with Archify, sibling set of the facta Beautiful series.
