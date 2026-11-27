# .github
TollWire organization profile &amp; community health files
<div align="center">

# ▌TollWire

### Rules checked **before** your AI coding agent acts.

[![guardrail](https://img.shields.io/npm/v/@tollwire/guardrail-plugin?style=for-the-badge&color=0ea5e9&label=guardrail)](https://www.npmjs.com/package/@tollwire/guardrail-plugin)
[![evidence](https://img.shields.io/npm/v/@tollwire/evidence-mcp?style=for-the-badge&color=e6a700&label=evidence-mcp)](https://www.npmjs.com/package/@tollwire/evidence-mcp)
[![license](https://img.shields.io/badge/license-PolyForm_NC_1.0.0-7c3aed?style=for-the-badge)](https://polyformproject.org/licenses/noncommercial/1.0.0/)

### [▶ Try the guardrail live in your browser →](https://tollwire.github.io/tollwire/#try)

[Website](https://tollwire.github.io/tollwire/) · [Repository](https://github.com/TollWire/tollwire) · [Quick start](https://github.com/TollWire/tollwire#quick-start) · [Security](https://github.com/TollWire/tollwire/blob/main/SECURITY.md)

</div>

A **policy guardrail for AI coding agents**: a `PreToolUse` hook checks file writes, shell commands and new dependencies **before** they run, blocks recognized violations, and records every decision in a hash-chained log. Runs locally, no network. **Defense in depth — not a sandbox.**

```mermaid
flowchart LR
  A["Coding agent<br/>Write · Bash · Edit"] -->|tool call| H{"TollWire hook<br/>PreToolUse"}
  H -->|no match · exit 0| S["System"]
  H -->|violation · exit 2| X["Blocked"]
  H --> L[("Hash-chained<br/>decision log")]
  L -. enterprise .-> SIEM["SIEM"]
```

<details>
<summary><b>🛡️ What it checks</b></summary>

| Check | Behaviour |
|---|---|
| **Protected paths** | Writes to config, policies, CI, git hooks, agent setup — and anything outside the project — are blocked. Symlink detours accounted for. |
| **Dangerous commands** | Shell commands matched against your rules before they run (force pushes, `sudo`, …). Known bypasses accounted for. |
| **Dependencies** | New packages checked against an allowlist. Default ships empty → installs blocked until you approve. |
| **Fail-closed** | If the hook can't run for a checked tool, the call is **blocked**, not allowed. |

</details>

<details>
<summary><b>⚡ Quick start (Claude Code)</b></summary>

```text
/plugin marketplace add TollWire/tollwire
/plugin install tollwire-guardrail@tollwire
/plugin install tollwire-evidence@tollwire
```

Needs Node.js ≥ 22.12. Verify the release first — see the [security notes](https://github.com/TollWire/tollwire#security-notes).

</details>

<details>
<summary><b>🤝 Supported agents</b></summary>

| Agent | Status |
|---|---|
| Claude Code | ✅ Enforced (fail-closed) |
| Codex CLI | ✅ Enforced · experimental |
| Cursor | ✅ Enforced with `failClosed` · experimental |
| Copilot CLI · Grok Build | ⚠️ Degraded (fail-open on timeout) · experimental |

Adapters are tested against each agent's documented hook format. Product names are trademarks of their owners; TollWire is not affiliated with or endorsed by them.

</details>

<details>
<summary><b>🔗 Evidence &amp; compliance</b></summary>

Every evaluation becomes an event in a hash chain you can verify. Event types carry **draft** mappings to ISO/IEC 27001, NIS2 and SOC 2 — **not audited, no certification**. The enterprise edition forwards the log to a SIEM (e.g. Wazuh). TollWire supplies records; it does not certify anything and does not replace an audit.

</details>

<details>
<summary><b>⚖️ Honestly scoped &amp; license</b></summary>

The check is a **blocklist**: what no rule recognizes is allowed. It does not analyze script files and works only if the agent loads the hook. **Run your agent in a container as well.** Source-available under **PolyForm Noncommercial 1.0.0** (not open source): noncommercial use is free, commercial use needs a license; free time-limited PoC licenses for pilots.

</details>
