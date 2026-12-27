# Cue

Building **local-first software**, **native mobile and desktop tools**, and **structured AI workflows**.  
Small surface area, minimal dependencies, data stays on-device.

---

## Featured Projects

| Project | Overview | Stack |
| :--- | :--- | :--- |
| [**ai-workbench**](https://github.com/Cue-x26/ai-workbench) | Vendor-neutral toolkit for terminal coding agents and web chat apps. Ships 609 `agentskills.io` skills, 14 flat MCP bundles, web starter packs, and a stdlib-only Python CLI (`mount.py`, `validate.py`). | Python (stdlib), MCP, `agentskills.io` |
| [**vault-zero**](https://github.com/Cue-x26/vault-zero) | Local-first structured personal database pairing a compiled Rust core with a native mobile interface. | Rust, UniFFI, Jetpack Compose |
| [**YieldZero**](https://github.com/Cue-x26/YieldZero) | Offline-first productivity suite built for cross-platform native speed and local SQLite persistence. | Kotlin, Compose Multiplatform, SQLDelight |

---

## Engineering Principles

* **Local-first by default:** Data stays on-device. Offline reliability is the baseline, not an afterthought.
* **Minimal dependencies:** Prefer standard libraries, native runtimes, and flat files over sprawling wrapper stacks.
* **Verification before shipping:** Schema validation, static checks, and automated test suites gate every release.
* **Portable formats:** Favor open specs (`agentskills.io`, SQLite, flat JSON) over vendor lock-in.

---

## Core Stack

* **Languages:** Rust, Kotlin, Python, TypeScript, POSIX Shell
* **UI & Persistence:** Compose Multiplatform, Jetpack Compose, SQLDelight, SQLite, UniFFI
* **AI Tooling:** `agentskills.io`, MCP, Claude Code, Codex CLI, Antigravity, Gemini CLI
* **Systems:** Linux, Git, GitHub Actions
