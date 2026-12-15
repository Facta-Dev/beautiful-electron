# Changelog

All notable changes to this project are listed here. Versions follow
[Semantic Versioning](https://semver.org/), and the version lives in
`.claude-plugin/plugin.json`.

## 2026-12-14

### Added

- Added the `design-critique-reviewer` agent (`.claude/agents/client/`): a
  foundation-first design critique of the renderer — ui-kit token reuse, MVVM
  status coverage, built-in accessibility and the Present / Fabricated /
  Absent audit — adapted from the ei2 `specialist-design` methodology agent,
  with its credits in `.claude/agents/client/CREDITS.md`.

### Changed

- The sibling registry and the 1:n statements now read the twenty-one-companion
  series: `beautiful-devops-cli`, `beautiful-devops-mobile` and
  `beautiful-devops-extension` joined the Beautiful repositories, so the README
  and the playbooks rule stop overstating the series size.
- The `review` skill's Open Code Review pre-pass landed, the skill validator
  parses `|` and `>` block scalars inside sequence items, and the harness
  example keys index ts and bash blocks separately. Findings from a review of
  that pre-pass were fixed across `check-skill.py`, `check-examples.py`,
  `examples.json` and the hook scripts.
- The per-repo hook variants were replaced with the canonical
  `ai-coding-playbook` scripts (cost-sync serializes its read-merge-write,
  knowledge-sync uses a portable `mkdir` lock), and the cost-sync sidecar
  files are ignored via `.gitignore`.

Established the changelog convention: every change to this repository ships a
dated entry here in the same change; `README.md` carries the synthesis and
link.

## [Unreleased]

## [0.1.2] - 2026-12-14

Released with this date's content: see the details below.


- Added an Open Code Review (`ocr`) pre-pass to the `review` skill: `ocr delegate preview|rule` selects the reviewable files and seeds the rule set, and a native `ocr review --model <tier>` pass can fold its line-level findings into the verdict.
- Added [`beautiful-devops`](https://github.com/Facta-Dev/beautiful-devops) as the fifteenth implementation; the series now reads fifteen implementations in the README and routing rule. The kit count stays thirteen.

- Added [`beautiful-mcp`](https://github.com/Facta-Dev/beautiful-mcp) as the fourteenth implementation; the series now reads fourteen implementations in the README and routing rule. The kit count stays thirteen.

- Documented the pre-code design contract ([`PLAYBOOK_BLUEPRINT.md`](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_BLUEPRINT.md)) in the routing rule and README; corrected the series count to thirteen.

### Added

- **Three skills for Electron 45 + TypeScript.** `electron-best-practices`
  steers new code toward the three-process model, a typed preload bridge, an
  origin- and window-checked IPC policy, a window-free domain/application
  core, MVVM over the renderer, typed storage with migrations, OS-keystore
  secrets, fuses and a strict CSP, signed updates, and the unbreakable layer
  contract. `electron-review` reviews a main process, preload bridge,
  renderer, IPC contract, packaging config, or diff, and ranks architecture
  and trust zones first. `electron-port` ports a legacy Electron app, a
  web/Tauri/Qt app, or a generic desktop app to Electron 45 with the same
  behavior.
- **A drop-in ESLint config.** `lints/eslint.config.mjs` (ESLint 9 flat
  config + typescript-eslint 8, strictTypeChecked) turns the layer contract
  into red-on-save output: `no-restricted-imports` keeps the renderer off
  `electron` and the SDK, `no-restricted-globals` keeps `process` and
  `require` out of the renderer and the domain; `no-eval`/`no-new-func`
  enforce the no-remote-code rule.
- **Proof that every rule fires.** `lints/check/` holds one deliberate
  violation per rule plus a clean file, and `scripts/check-lints.sh` runs
  eslint and tsc over both, bounded and with stderr surfaced.
- **A skill validator, an example compiler, and a test suite.**
  `scripts/check-skill.py` checks frontmatter, links, eval cases and the
  plugin manifests; `scripts/check-examples.py` compiles every `ts` block;
  `tests/` covers the validator, the wording contracts, the lints config and
  the repo gates.
- **A worked review.** `examples/review-insecure-ipc.md` shows the report
  shape and the architecture-first ranking on a small insecure IPC bridge.

[Unreleased]: https://github.com/Facta-Dev/beautiful-electron/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/Facta-Dev/beautiful-electron/compare/v0.1.1...v0.1.2
