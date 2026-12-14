<p align="center">
  <img src="assets/icon.png" alt="Beautiful Electron: a cyan orbit ring around a white nucleus on a dark field" width="160">
</p>

# Beautiful Electron

Three standard [Agent Skills](https://agentskills.io) and a lints config that
teach coding agents to write, review, port, and enforce idiomatic **Electron
desktop applications on Electron 45 + TypeScript**:

- **`electron-best-practices`** loads whenever an agent writes or changes an
  Electron app, and steers it toward the three-process model, a typed preload
  bridge, an origin-checked IPC policy, and a window-free core.
- **`electron-review`** reviews existing code — a main process, preload
  bridge, renderer, IPC contract, packaging config, or diff — and writes a
  prioritized report where every finding cites the rule it breaks and shows
  the fix.
- **`electron-port`** ports a legacy Electron app, a web, Tauri or Qt app, or
  a generic desktop app to Electron 45 with the same behavior, porting the
  original tests first.
- **`lints/`** is a drop-in ESLint 9 flat config whose layer walls and
  no-remote-code rules run in CI.

They work with Claude Code, OpenAI Codex, GitHub Copilot, Cursor, Gemini CLI,
and any other agent that reads the Agent Skills format.

### Changelog

Every change to this repository is recorded in
[CHANGELOG.md](CHANGELOG.md) — Keep a Changelog format, dated entries,
newest first (see CLAUDE.md for the convention). Latest, in one line: the
sibling registry swept to the twenty-one-companion series, the canonical
playbook hook scripts replaced the per-repo variants, the Open Code
Review pre-pass landed with its findings fixed, and the
`design-critique-reviewer` agent added a foundation-first renderer design
critique adapted from ei2's `specialist-design` methodology.

## The playbooks

These skills are the runnable, machine-checked enforcement of the
[facta playbooks](https://github.com/Facta-Dev/ai-coding-playbook). Start with
[`PLAYBOOK_MASTER.md`](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_MASTER.md) — the catalog, precedence and
cross-playbook invariants — then read
[`PLAYBOOK_DESKTOP_ELECTRON.md`](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_DESKTOP_ELECTRON.md) for this stack, and use this repository as
the worked example. The set has the master plus the platform playbooks indexed in the playbook set's README §3,
split into `_PART<n>` files where needed; the repository also ships thirteen
runnable kits (Go, Rust, Node.js, Python, Java, extension, desktop,
desktop-electron, React Native, Android, iOS, frontend, CLI), the
model-routing guide and the instruction-budget tooling. The shared contracts
(`PLAYBOOK_URLS.md`, `PLAYBOOK_TESTS.md`, `PLAYBOOK_SECURITY.md`,
`PLAYBOOK_AUDIT.md`, `PLAYBOOK_CLAUDE_CODE.md`) apply across the series.

This repository is one of the twenty-one implementations of the single playbook
set (the **1:n** series: `ai-coding-playbook` is the 1, the Beautiful
repositories are the n). It implements `PLAYBOOK_DESKTOP_ELECTRON.md`; the
playbook governs this
repository, and implementation gaps are reported upstream. The rule is in
[`PLAYBOOK_MASTER_PART3.md` §12](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_MASTER_PART3.md).

Before this repository's build, review or port skills run, a system or change is designed under [`PLAYBOOK_BLUEPRINT.md`](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_BLUEPRINT.md): the user-scope `blueprint` skill interviews, locks the stack, and hands off a self-contained bundle naming this repository as the implementation.

## Why

Electron apps fail in ways a web app does not: the main process and the
renderer share one binary, the preload bridge is the only thing standing
between the two, and a window is a security boundary that a single `webPreferences`
flag can remove. The expensive bugs are structural:

- `nodeIntegration: true`, or a `contextIsolation: false` preload.
- An `ipcMain.handle` that trusts the sender and the payload.
- A `webContents.loadURL` of remote content in the app window.
- A secret in `localStorage`, in a renderer log, or in the bundle.
- A `BrowserWindow` created per feature, each with its own lifecycle.
- An unpacked binary shipped without fuses, so `RunAsNode` and cookie
  decryption are still on.

Beautiful Electron is the contract that catches those before review.

## Agent kit (Claude Code)

This repo carries the `desktop-electron` kit plane from
[`ai-coding-playbook`](https://github.com/Facta-Dev/ai-coding-playbook):
`.claude/agents`, `.claude/skills`, `.claude/commands`, and the
`model-routing:ollama` block in `CLAUDE.md`. Some agents in this pack are
Facta-Dev customizations of ei2 methodology agents
([https://facta.dev/products/ei2](https://facta.dev/products/ei2)), used under
their MIT license; each adapted agent names its upstream in a provenance
comment and a `CREDITS.md` beside it.

Verify or repair the wiring from the playbook checkout:

```
bash ai-coding-playbook/scripts/claude-kit/configure-repo.sh . --kit=desktop-electron --check
```

`configure-repo.sh` is idempotent, never deletes, and backs up
`.claude/settings.json` under `.claude/backups/` before any merge.

## Toolchain

The repository is built and maintained with the same code-intelligence and
token stack as the Beautiful series, installed and wired by
[`ai-coding-playbook`](https://github.com/Facta-Dev/ai-coding-playbook):

| Tool | Role in this repository |
| --- | --- |
| [Archify](https://github.com/tt-a1i/archify) | Generates the repository diagrams in `docs/architecture/` as explorable HTML, typed JSON and SVG exports. |
| [Graphify](https://github.com/Graphify-Labs/graphify) | Builds the queryable knowledge graph at `graphify-out/graph.json`; `/graphify` and `graphify query` answer cross-file questions. |
| [CodeGraph](https://github.com/colbymchenry/codegraph) | Indexes symbols into `.codegraph/`; `codegraph explore`, `impact` and `affected` answer structural questions before grep. |
| [RTK](https://github.com/rtk-ai/rtk) | Token-optimized shell proxy: a `PreToolUse` hook rewrites commands and `rtk gain` reports the savings. |
| [Open Code Review](https://github.com/Facta-Dev/open-code-review) | Runs the deterministic review pre-pass: `ocr delegate` selects the reviewable files and rules, and `ocr review` adds line-level findings with a per-run model tier. |
| [claudectx](https://github.com/Horilla/claudectx) | Audits what the context loads and what it costs; `npx claudectx analyze` is read-only. |
| [Codebase Memory MCP](https://github.com/DeusData/codebase-memory-mcp) | Optional second code graph over MCP, with the startup timeouts its large binary needs. |
| [Understand Anything](https://github.com/Egonex-AI/Understand-Anything) | Codebase-comprehension plugin: layers, guided tours and the knowledge-graph dashboard. |
| [claude-code-cli-cost-tracker](https://github.com/Facta-Dev/claude-code-cli-cost-tracker) | Stop-hook accounting: per-model token totals, with USD, land in `.claude/costs.json`. |

`scripts/hooks/knowledge-sync.sh` runs `codegraph sync` and `graphify update`
after an edit and when a response ends; `scripts/hooks/cost-sync.sh` bills the
session. The `memory-ops` rule in `.claude/rules/memory-ops.md` makes the order
explicit: CodeGraph and Graphify before grep, the repository `MEMORY.md` before
re-deriving history. The indexes and the cost file are local to the checkout and
gitignored; nothing here is imported by the product build.

Install reference and the verified versions: [`PLAYBOOK_INSTALL.md` §4.2](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_INSTALL.md#42-code-intelligence-and-token-tools) and the [playbook README §4.4](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/README.md#44-the-ai-toolchain).

## Install

### Claude Code

```bash
/plugin marketplace add Facta-Dev/beautiful-electron
/plugin install beautiful-electron@beautiful-electron
```

### OpenAI Codex and ChatGPT

The repository ships a portable `plugin.json` with the `com.openai` interface
block. Point Codex at the repository, or package it with:

```bash
python3 scripts/package-openai-plugin.py --out beautiful-electron.zip
```

### Any agent

Copy `skills/electron-best-practices`, `skills/electron-review`, and
`skills/electron-port` into your agent's skills directory. Each skill is a
`SKILL.md` plus a `references/` digest; no runtime, no network.

## A worked example

Without the skill, an agent writes a preload that hands the renderer the whole
IPC surface:

```ts
// Without the skill: every channel is open, and the payload is trusted.
contextBridge.exposeInMainWorld("api", {
  invoke: (channel: string, payload: unknown) => ipcRenderer.invoke(channel, payload),
  readFile: (path: string) => ipcRenderer.invoke("fs:read", path),
});
```

Problems: the renderer can call any channel, including `fs:read` with any
path; the payload is never validated; the renderer holds a raw `ipcRenderer`
handle, so a compromised page can reach every main-process handler.

With the skill, the preload exposes one typed RPC and the main process
authenticates the sender before the request reaches the core:

```ts
// With the skill: one typed RPC, validated in the main process.
contextBridge.exposeInMainWorld("hmd", {
  rpc: <T extends IpcType>(type: T, payload: IpcRequest<T>) =>
    ipcRenderer.invoke("rpc", { v: 1, id: newId(), type, payload }),
});
```

```text
// main/ipc-policy.ts — the sender is checked before the payload is parsed.
authorize(envelope, windowKind, senderOrigin, expectedOrigin, mainFrame)
  → rejects a wrong origin, a child frame, an unknown type, a window the
    channel does not target, and a payload that fails the request schema.
```

The layer contract, the sender table and the storage rules are in
[`skills/electron-best-practices/references/electron-architecture.md`](skills/electron-best-practices/references/electron-architecture.md).

## The architecture contract

```text
renderer (React)  ──►  typed RPC  ──►  main (ipc-pep → policy)  ──►  core
preload: the only bridge; no ipcRenderer, no generic channel string
core:  adapters  ──►  application  ──►  domain
```

| Layer | Owns | Must not import |
|---|---|---|
| **domain** | Entities, rules, ports | `electron`, `node:*`, DOM, React, the SDK |
| **application** | Use cases, orchestration, policy | `electron`, `node:*`, DOM, React |
| **adapters** | Storage, SDK, realtime, secrets | UI components |
| **preload** | The typed bridge | the renderer, core internals |
| **renderer** | Render, forward events, a11y | `electron`, `node:*`, the SDK |
| **core** | Ports and pure types | everything else |

The unbreakable rules:

1. The renderer never holds `ipcRenderer` and never imports `electron`.
2. `domain` and `application` never touch `electron`, `node:*` or the DOM.
3. Every request is authenticated by sender origin, authorized by the window
   and channel table, and parsed by a schema.
4. The preload bridge exposes typed calls only; there is no generic channel
   passthrough.
5. The page never receives a token.

## The lints config

[`lints/eslint.config.mjs`](lints/eslint.config.mjs) is a copy-in ESLint 9
flat config. It pins:

- **Layer walls:** `no-restricted-imports` for the renderer, the preload and
  the SDK; `no-restricted-globals` for `process` and `require` in the
  renderer and the domain.
- **No remote code:** `no-eval`, `no-new-func`, `no-debugger`, `no-alert`.
- **Type discipline:** `ban-ts-comment`, `consistent-type-imports`,
  `explicit-module-boundary-types`, `no-unnecessary-type-assertion`,
  `switch-exhaustiveness-check`.
- **Async discipline:** `no-floating-promises`, `no-misused-promises`.
- **Silencing:** eslint-comments requires a description and rejects an
  unlimited disable.
- **One logger:** `no-console`.

[`lints/check/`](lints/README.md) is the violation harness: one deliberate
file per rule with a `// expect:<rule>` marker, plus a clean control.
[`scripts/check-lints.sh`](scripts/check-lints.sh) fails if a marked rule stays
quiet, if anything unmarked fires, or if `tsc --noEmit` fails on the same
files.

## What it does not do

- The skills contain instructions and reference text only. They make no
  network calls and collect no data ([PRIVACY.md](PRIVACY.md)).
- When a Node.js toolchain is available, the skills run `tsc`, `eslint`, and
  `vitest` on your project; without one, they work from the code alone.
- The lint config is a copy-in unit, not a dependency.
- The skills do not replace a signing, notarization or update review; they
  tell the agent what those must prove.

## Repository layout

```text
skills/
  electron-best-practices/  SKILL.md + references/ (Electron platform,
                             security, architecture, strict TypeScript)
  electron-review/          SKILL.md (report format, ranking, waived gates)
  electron-port/            SKILL.md (legacy/web/Tauri/Qt → Electron 45)
lints/
  eslint.config.mjs         the drop-in
  check/                    the violation harness + byte-identical config
scripts/
  check-skill.py            frontmatter, links, evals, manifests
  check-lints.sh            every pinned rule fires
  check-examples.py         TypeScript blocks compile
  check-build.sh            the example builds and runs its tests
  examples.json             the ledger of deliberately skipped blocks
  package-openai-plugin.py
tests/                      validator, wording, lints-config and gate tests
examples/
  minimal/                  a runnable Electron example
  review-insecure-ipc.md    a full worked review
docs/
  architecture/             the architecture index
```

## Sources

- The Electron security documentation (context isolation, the preload
  bridge, CSP, fuses, remote content, `safeStorage`).
- The Electron process-model, packaging and update guides (the utility
  process, `utilityProcess.fork`, asar, code signing, auto-update).
- The facta desktop handbook (`PLAYBOOK_DESKTOP_ELECTRON.md`): the three
  trust zones, the IPC policy, storage and the outbox, the performance
  budget, enterprise policy.

## Contributing

Rule proposals are welcome; open an issue with the
[rule template](.github/ISSUE_TEMPLATE/propose-a-rule.yml) and a source. A
rule without a source and a failing example is a preference, not a rule. See
[CONTRIBUTING.md](CONTRIBUTING.md).

## Siblings

Beautiful Electron is part of the Beautiful series for the facta playbooks, the
21 implementations of [ai-coding-playbook](https://github.com/Facta-Dev/ai-coding-playbook):
[beautiful-android](https://github.com/Facta-Dev/beautiful-android),
[beautiful-cli](https://github.com/Facta-Dev/beautiful-cli),
[beautiful-cli-rust](https://github.com/Facta-Dev/beautiful-cli-rust),
[beautiful-desktop-gpui](https://github.com/Facta-Dev/beautiful-desktop-gpui),
[beautiful-devops](https://github.com/Facta-Dev/beautiful-devops),
[beautiful-devops-cli](https://github.com/Facta-Dev/beautiful-devops-cli),
[beautiful-devops-extension](https://github.com/Facta-Dev/beautiful-devops-extension),
[beautiful-devops-frontend](https://github.com/Facta-Dev/beautiful-devops-frontend),
[beautiful-devops-mobile](https://github.com/Facta-Dev/beautiful-devops-mobile),
[beautiful-extension](https://github.com/Facta-Dev/beautiful-extension),
[beautiful-go](https://github.com/Facta-Dev/beautiful-go),
[beautiful-ios](https://github.com/Facta-Dev/beautiful-ios),
[beautiful-j2ee](https://github.com/Facta-Dev/beautiful-j2ee),
[beautiful-mcp](https://github.com/Facta-Dev/beautiful-mcp),
[beautiful-nodejs](https://github.com/Facta-Dev/beautiful-nodejs),
[beautiful-python](https://github.com/Facta-Dev/beautiful-python),
[beautiful-qt](https://github.com/Facta-Dev/beautiful-qt),
[beautiful-react](https://github.com/Facta-Dev/beautiful-react),
[beautiful-react-native](https://github.com/Facta-Dev/beautiful-react-native),
[beautiful-rust](https://github.com/Facta-Dev/beautiful-rust).

The playbook is the normative 1 in the 1:n series; this repository is one of the
21 implementations, and every sibling ships the same three-skill shape.

## Architecture diagrams

Architecture diagrams are generated with [Archify](https://github.com/tt-a1i/archify)
into `docs/architecture/` as standalone, explorable HTML pages plus the typed JSON
source and an SVG export - never hand-drawn. Regenerate the set after a structural
change, cite file:line evidence, and keep nothing under `docs/` imported by the build.

<p align="center">
  <img src="docs/architecture/c4-containers.svg" alt="Beautiful Electron container architecture: the main process, the preload bridge and the sandboxed renderer in three trust zones, the window-free core utility process behind the Backend API and the secret store, with the Agent Skills, the ESLint drop-in and the CI gates framed as the delivery mechanism" width="820">
</p>

| Diagram | SVG | What it shows |
|---|---|---|
| [c4-containers](docs/architecture/c4-containers.html) | [svg](docs/architecture/c4-containers.svg) | Container view: the three trust zones (main, preload, sandboxed renderer) plus the window-free core utility process, the Backend API and the secret store, with the Agent Skills, the ESLint drop-in and the CI gates framed as the delivery mechanism |
| [services-slices](docs/architecture/services-slices.architecture.html) | [svg](docs/architecture/services-slices.architecture.svg) | Module topology: the three processes with the core's adapters, application and domain layering, the `no-restricted-imports` walls between them, and the tests and scripts that prove the walls fire |
| [auth-algorithm](docs/architecture/auth-algorithm.workflow.html) | [svg](docs/architecture/auth-algorithm.workflow.svg) | The IPC algorithm: the sender is checked before the payload is parsed, the core authorizes, the server decides, and a rejection is an error value, not a throw |
| [outbox-algorithm](docs/architecture/outbox-algorithm.workflow.html) | [svg](docs/architecture/outbox-algorithm.workflow.svg) | The async path adapted from a transactional outbox: the durable spool in the core, delivery and dedupe through the SDK, and the projection cache that is not the outbox |
| [auth-sequence](docs/architecture/auth-sequence.sequence.html) | [svg](docs/architecture/auth-sequence.sequence.svg) | One typed RPC in time: the renderer page, the one preload bridge, Main's `ipc-pep` sender check and the core's use case, with the secret held behind the `SecretStorePort` so the page never receives a token |
| [outbox-sequence](docs/architecture/outbox-sequence.sequence.html) | [svg](docs/architecture/outbox-sequence.sequence.svg) | The async path in time: the promise round-trip over the bridge and `ipc-pep` into the core use case, with realtime as a push, not a poll |
| [database-dataflow](docs/architecture/database-dataflow.dataflow.html) | [svg](docs/architecture/database-dataflow.dataflow.svg) | Where state lives across Renderer, Preload, Main, Core and Stores: every layer runs where its dependencies live, secrets stay in the main-side stores, and nothing on the must-not-leak list reaches the page |
| [runtime-lifecycle](docs/architecture/runtime-lifecycle.lifecycle.html) | [svg](docs/architecture/runtime-lifecycle.lifecycle.svg) | The app lifecycle: `app.whenReady`, `createWindow()`, serving `rpc` over `app://`, `window-all-closed`, `app.quit()` and the macOS `activate` path - the window is the lifecycle unit |

## License

MIT — see [LICENSE](LICENSE).
