<div align="center">
  <img src="./banner.svg" alt="Cue-x26 Banner" width="100%" />
  <br /><br />
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Linux-111827?style=flat-square&logo=linux&logoColor=FCC624" alt="Linux" />
  <img src="https://img.shields.io/badge/MCP-10B981?style=flat-square&logoColor=white" alt="MCP" />
</div>

<br />

### Shipped

<table>
  <tr>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/Cue-x26/ai-workbench">ai-workbench</a></h3>
      <img src="https://img.shields.io/badge/agentskills.io-38BDF8?style=flat-square" alt="agentskills.io" />
      <img src="https://img.shields.io/badge/Python_stdlib-3776AB?style=flat-square" alt="Python stdlib" />
      <br /><br />
      Vendor-neutral toolkit for terminal coding agents and web chat apps.
      <br /><br />
      <code>609 skills</code> · <code>14 MCPs</code> · <code>mount.py</code>
    </td>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/Cue-x26/vault-zero">vault-zero</a></h3>
      <img src="https://img.shields.io/badge/Rust-CE422B?style=flat-square" alt="Rust" />
      <img src="https://img.shields.io/badge/Compose-4285F4?style=flat-square" alt="Jetpack Compose" />
      <br /><br />
      Local-first structured personal database with a compiled native core.
      <br /><br />
      <code>Rust</code> · <code>UniFFI</code> · <code>Jetpack Compose</code>
    </td>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/Cue-x26/YieldZero">YieldZero</a></h3>
      <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square" alt="Kotlin" />
      <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square" alt="SQLite" />
      <br /><br />
      Offline-first productivity suite built for cross-platform native speed.
      <br /><br />
      <code>Compose MP</code> · <code>SQLDelight</code>
    </td>
  </tr>
</table>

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
