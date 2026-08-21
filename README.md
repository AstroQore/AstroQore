<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
  <img alt="AstroQore — the local control plane for AI coding" src="./assets/hero-light.svg" width="100%">
</picture>

<p align="center">
  <strong>Building the local control plane around AI coding.</strong><br>
  See every agent. Understand every token. Connect the models you already pay for.<br>
  <sub>把 AI coding 的任务、用量、会话与模型入口，做成一套安静、可靠、可观察的本地基础设施。</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white" alt="Swift">
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white" alt="macOS">
  <img src="https://img.shields.io/badge/local--first-2ea44f?style=flat-square" alt="Local first">
</p>

## Two ways to see the system

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/AstroQore/auspex"><img src="https://raw.githubusercontent.com/AstroQore/auspex/main/docs/screenshots/board.png" alt="Auspex live agent board" width="100%"></a>
      <h3><a href="https://github.com/AstroQore/auspex">Auspex</a></h3>
      <p>A native command center for every coding agent on your Mac: what is running, what finished, and what needs you now.</p>
      <p><code>Swift</code> <code>SwiftUI</code> <code>macOS</code></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/AstroQore/vibe-bar"><img src="https://raw.githubusercontent.com/AstroQore/vibe-bar/main/docs/screenshots/workbench-usage.png" alt="Vibe Bar usage workbench" width="100%"></a>
      <h3><a href="https://github.com/AstroQore/vibe-bar">Vibe Bar</a></h3>
      <p>A quiet macOS dashboard for AI subscription quotas, reset forecasts, per-request usage, local token costs, sessions, and skills.</p>
      <p><code>Swift</code> <code>SwiftUI</code> <code>MCP</code></p>
    </td>
  </tr>
</table>

<sub>The screenshots above come from each app's real demo mode: the shipping UI with synthetic or anonymized data, not generated mockups.</sub>

## Six core projects

<table>
  <tr>
    <td width="50%" valign="top">
      <sub>OBSERVE · ATTENTION</sub>
      <h3><a href="https://github.com/AstroQore/auspex">Auspex</a></h3>
      <p>Turns local agent sessions and explicit task signals into one live board, spatial workspace, trajectory, and task roost.</p>
    </td>
    <td width="50%" valign="top">
      <sub>OBSERVE · QUOTA &amp; COST</sub>
      <h3><a href="https://github.com/AstroQore/vibe-bar">Vibe Bar</a></h3>
      <p>Forecasts subscription windows and explains the local usage, cost, sessions, skills, and provider health behind them.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <sub>SUBSTRATE · SESSIONS</sub>
      <h3><a href="https://github.com/AstroQore/agent-session-kit">Agent Session Kit</a></h3>
      <p>A privacy-first Swift package for discovering, tailing, indexing, and reducing local sessions across the major coding-agent harnesses.</p>
    </td>
    <td width="50%" valign="top">
      <sub>GATEWAY · CURSOR</sub>
      <h3><a href="https://github.com/AstroQore/cursor2api">cursor2api</a></h3>
      <p>Uses a Cursor subscription as an OpenAI-compatible API by speaking Cursor's agent protocol directly—real tool calls, streaming, and multi-account routing.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <sub>GATEWAY · OPENDESIGN</sub>
      <h3><a href="https://github.com/AstroQore/opendesign2api">opendesign2api</a></h3>
      <p>Exposes the models in an official OpenDesign Vela login through a small local OpenAI-compatible gateway for JSON and SSE clients.</p>
    </td>
    <td width="50%" valign="top">
      <sub>ROUTING · CPA</sub>
      <h3><a href="https://github.com/AstroQore/cpa-plugin-codex-responses-lite">Codex Responses Lite Rules</a></h3>
      <p>A narrow CLIProxyAPI interceptor that selects CPA's native Responses Lite path for exact provider/model pairs—without rewriting bodies or owning credentials.</p>
    </td>
  </tr>
</table>

## One local-first stack

```text
        ┌────────────────────── surfaces ──────────────────────┐
        │                 Auspex · Vibe Bar                    │
        └──────────────────────────┬────────────────────────────┘
                                   │
                           agent-session-kit
                                   │
                ┌──────────────────┴──────────────────┐
                │                                     │
           cursor2api                          opendesign2api
                └────────────── OpenAI-compatible ────┘
                                   │
                      CPA Responses Lite rules
```

```text
local-first          keep sensitive data close to its owner
observable-by-design make task, failure, quota, and cost legible
compatible-at-edges  meet existing clients at stable interfaces
boring-when-running  engineer the excitement out of operations
```

<p align="center">
  <a href="https://github.com/AstroQore?tab=repositories"><strong>Explore all repositories →</strong></a>
</p>
