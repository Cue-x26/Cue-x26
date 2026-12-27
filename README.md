<img src="./banner.svg" alt="Cue-x26" width="100%" />

### Shipped

#### [ai-workbench](https://github.com/Cue-x26/ai-workbench)
![agentskills.io](https://img.shields.io/badge/agentskills.io-38BDF8?style=flat-square) ![Python stdlib](https://img.shields.io/badge/Python_stdlib-3776AB?style=flat-square)
> Vendor-neutral toolkit for terminal coding agents and web chat apps.  
> `609 skills` · `14 MCPs` · `mount.py` · `validate.py`

#### [vault-zero](https://github.com/Cue-x26/vault-zero)
![Rust](https://img.shields.io/badge/Rust-CE422B?style=flat-square) ![Jetpack Compose](https://img.shields.io/badge/Compose-4285F4?style=flat-square)
> Local-first structured personal database with a compiled native core.  
> `Rust` · `UniFFI` · `Jetpack Compose`

#### [YieldZero](https://github.com/Cue-x26/YieldZero)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square)
> Offline-first productivity suite built for cross-platform native speed.  
> `Kotlin` · `Compose MP` · `SQLDelight`

---

### Spec

```toml
[architecture]
local_first  = true
dependencies = "minimal"
verification = ["schema-lint", "static-audit", "automated-tests"]
formats      = ["agentskills.io", "sqlite", "flat-json"]

[agents]
cli = ["Claude Code", "Codex CLI", "Antigravity", "Gemini CLI"]
web = ["Claude.ai", "ChatGPT", "Gemini Web"]
```
