<p align="center">
  <a href="https://toolsenabled.ai">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ToolsEnabled/.github/main/profile/te-banner-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ToolsEnabled/.github/main/profile/te-banner-light.svg">
      <img src="https://raw.githubusercontent.com/ToolsEnabled/.github/main/profile/te-banner-dark.svg" alt="ToolsEnabled / TEHarness — Multi-lead 24-bit terminal harness" width="880">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://github.com/ToolsEnabled/teharness"><strong>TEHarness</strong></a> &middot;
  <a href="https://toolsenabled.ai">Website</a> &middot;
  <a href="https://toolsenabled.ai/download/">Downloads</a> &middot;
  <a href="https://toolsenabled.ai/pricing/">Pricing</a> &middot;
  <a href="https://toolsenabled.ai/account/#teci-api">Free TECI / TE Orch API Key</a> &middot;
  <a href="https://toolsenabled.ai/feedback/">Feedback</a>
</p>

---

## Flagship Product: [TEHarness](https://github.com/ToolsEnabled/teharness)

**[TEHarness](https://github.com/ToolsEnabled/teharness)** is a source-available (**FSL-1.1-MIT**, converts to MIT in two years) multi-lead 24-bit terminal harness for **macOS**, **Windows**, and **Linux**.

Run your unmodified official **Claude Code**, **Codex**, **Antigravity**, **Grok**, and **ACP** CLIs side by side in one fast native terminal workspace — with **Shared Board (`/board`)** coordination, **Per-Lead Fleet mode**, full-height Side Chat, live tool & thinking traces, isolated git worktrees, and a verifiable receipt for every turn.

- **Local-first & zero phone-home by default:** Runs directly on your machine with zero runtime npm dependencies. Drives your installed CLIs from `PATH` (with macOS `Codex.app`, `Antigravity.app`, and Homebrew/user-local CLI auto-discovery) and never extracts, scrapes, or proxies provider OAuth tokens.
- **Optional hosted Research Preview (`$0`, off by default):** Generate one free ToolsEnabled account API key at **[toolsenabled.ai/account/#teci-api](https://toolsenabled.ai/account/#teci-api)** (no credit card required) to opt into hosted **TECI** and metadata-only **`TE > TE Orch`** routing (fail-open local fallback; direct CLIs stay 100% local).
- **Optional multi-machine connectivity:** Reach your other computers over SSH, self-host our MIT [`ToolsEnabled/relay`](https://github.com/ToolsEnabled/relay) for `$0`, or pair up to 6 computers across any network with managed **TEHarness Connect** (`$8/mo`).

### Quick Install

```bash
# Recommended — macOS, Windows & Linux (Node 20+; 22.19+ for Fleet V6)
npm install -g @toolsenabled/teharness

# Or run once without installing
npx @toolsenabled/teharness
```

```bash
# macOS & Linux — Homebrew
brew install toolsenabled/tap/teharness

# macOS & Linux — zero-prerequisite standalone bundle (bundles Node 24, SHA-256 verified)
curl -fsSL https://toolsenabled.ai/install.sh | sh
```

```powershell
# Windows x64 — Authenticode-signed by ToolsEnabled, Inc. (bundles Node 24, SHA-256 verified)
irm https://toolsenabled.ai/install.ps1 | iex
```

Update any existing install with `teharness --update` (read-only check: `teharness --update --check`). Checksums and standalone archives are published on [GitHub Releases](https://github.com/ToolsEnabled/teharness/releases) and [toolsenabled.ai/download](https://toolsenabled.ai/download/).

---

## Repositories

### Flagship Product & Packaging

| Repository | License | Description |
| --- | --- | --- |
| **[teharness](https://github.com/ToolsEnabled/teharness)** | FSL-1.1-MIT | **Main product.** Multi-lead 24-bit terminal harness for Claude Code, Codex, Antigravity, Grok, and ACP CLIs (`macOS`, `Windows`, `Linux`). |
| **[homebrew-tap](https://github.com/ToolsEnabled/homebrew-tap)** | FSL-1.1-MIT | Official Homebrew tap (`brew install toolsenabled/tap/teharness`). |
| **[relay](https://github.com/ToolsEnabled/relay)** | MIT | Self-hostable end-to-end sealed X25519 rendezvous relay for TEHarness (`--relay`). |

### Open Research & Benchmarks

Public benchmarks, reproducible evaluation environments, and [open preprints](https://toolsenabled.ai/#research) (`TEAA`, `f(x)`, `Head Gasket Bench`, `Byte-Interval Mediation`):

| Repository | License | Description |
| --- | --- | --- |
| **[head-gasket-bench](https://github.com/ToolsEnabled/head-gasket-bench)** | MIT | MCP agent safety and boundary benchmark: environment, independent scorer, run records, and report. |
| **[engine-bench](https://github.com/ToolsEnabled/engine-bench)** | MIT | Fixed-prompt CAD benchmark scoring agent-built 1.6L inline-four assemblies against an 894-part reference. |
| **[toolsenabled-bench](https://github.com/ToolsEnabled/toolsenabled-bench)** | MIT | Local benchmark builder with frozen protocols and portable evidence-backed studies. |
| **[toolsenabled-sim](https://github.com/ToolsEnabled/toolsenabled-sim)** | MIT | Shared physics simulation world driven by AI agents over MCP with deterministic replay. |

### Earlier Open-Source Building Blocks & Plugins

Earlier standalone MCP servers, plugins, and architecture components that paved the way for TEHarness — kept public and intact for reference and reuse:

| Repository | License | Description |
| --- | --- | --- |
| **[teaa](https://github.com/ToolsEnabled/teaa)** | MIT | TEAA (ToolsEnabled Agent Architecture): Fleet, ToolsEngine, and Knowledge through one local MCP connection. |
| **[teaa-extended](https://github.com/ToolsEnabled/teaa-extended)** | MIT | TEAA plus Full Remote Access and Hub for cross-computer coordination. |
| **[fleet](https://github.com/ToolsEnabled/fleet)** | MIT | Fleet V5 contract-driven subagent coordination over MCP. |
| **[knowledge](https://github.com/ToolsEnabled/knowledge)** | MIT | Project briefs and decisions stored in a local Git repository and served over MCP. |
| **[toolsengine](https://github.com/ToolsEnabled/toolsengine)** | MIT | Portable stdio MCP server providing sandboxed headless Chromium, workspace tools, and web extraction. |
| **[toolsenabled-engine](https://github.com/ToolsEnabled/toolsenabled-engine)** | MIT | Earlier Fleet agent mediation for Codex and Claude Code inside OpenShell sandboxes. |
| **[toolsenabled-fleet-claude-plugin](https://github.com/ToolsEnabled/toolsenabled-fleet-claude-plugin)** | MIT | Earlier Fleet subagent coordination plugin for Claude Code. |
| **[toolsenabled-fleet-mcp](https://github.com/ToolsEnabled/toolsenabled-fleet-mcp)** | MIT | Earlier standalone Fleet MCP server packaged as a Codex plugin. |
| **[toolsenabled-data-claude-plugin](https://github.com/ToolsEnabled/toolsenabled-data-claude-plugin)** | MIT | Local read-only CSV/TSV/DuckDB data analysis plugin for Claude Code. |

---

**Website:** [toolsenabled.ai](https://toolsenabled.ai/) &middot; **Docs:** [TEHarness README](https://github.com/ToolsEnabled/teharness#readme) &middot; **X:** [@toolsenabled](https://x.com/toolsenabled) &middot; **Reddit:** [u/toolsenabled](https://www.reddit.com/user/toolsenabled) &middot; **Support:** support@toolsenabled.ai &middot; **Security:** security@toolsenabled.ai

© 2026 ToolsEnabled, Inc. Each repository is licensed as indicated in its `LICENSE` file (`FSL-1.1-MIT` for TEHarness; `MIT` for standalone open-source components). ToolsEnabled is independent and is not affiliated with or endorsed by Anthropic, OpenAI, Google, xAI, or any other AI provider; their names and trademarks belong to their respective owners.
