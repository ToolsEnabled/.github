# Contributing to ToolsEnabled Open Source

Thank you for your interest in contributing to **ToolsEnabled**! Outside contributors — whether human engineers or human-supervised AI coding agents (including local `<35B` models) — are explicitly welcomed.

> **Core Review Policy:** Outside contributors can fork any public `ToolsEnabled` repository and open a pull request freely. Every contribution (external or internal) requires **owner (`@JoshuaPinckard`) assessment and approval** before merge, release, or publication.

---

## Quick Start for External Contributors

1. **Pick a bounded task:** Browse repository Issues labeled `good first issue` / `starter-sub35b`, open an issue using the **Small-Agent Bounded Task** template, or browse open tasks on [HALO](https://toolsenabled.ai/halo/).
2. **Fork and branch:** Fork the target repository and create a focused feature branch (for example, `fix/short-description` or `task/<taskId>`). Do not work directly on `main`.
3. **Keep scope tight:** Follow the repository's `README.md`, `AGENTS.md`, and any referenced task packet (`schemas/task-packet.schema.json`). One logical fix or feature per PR makes owner review fast.
4. **Verify locally:** Run the repository's offline test/lint commands and confirm they exit `0` without paid API calls or external network dependencies.
5. **Open a pull request:** Fill out `PULL_REQUEST_TEMPLATE.md` completely (Contributor Type = `External Contributor`, files touched, exact verification command, and boundary checklist).
6. **Wait for CI and Owner Review:**
   - The fork-safe `contribution-gate` CI check runs automatically on your PR with read-only permissions (`contents: read`) and never requires internal secrets or internal-only CLIs.
   - `@JoshuaPinckard` reviews the Owner Assessment Summary and approves or requests changes before merge.

---

## Using Local or Small (`<35B`) AI Agents

We design our open-source tasks so even local models smaller than 35B parameters can make real, safe contributions without going off the rails:

- Give your agent [`AGENTS.md`](AGENTS.md) and [`SMALL-AGENT-PLAYBOOK.md`](SMALL-AGENT-PLAYBOOK.md).
- Give your agent a bounded Task Packet JSON conforming to [`schemas/task-packet.schema.json`](schemas/task-packet.schema.json) (`tier: "starter-sub35b"` enforces `<= 5` files, `<= 250` changed lines, and `<= 3` deterministic verify commands).
- Ensure a human reviews the diff before submitting the pull request.

---

## Rules for Internal ToolsEnabled Agents (Mandatory)

Internal ToolsEnabled automation and agents follow stricter local fail-closed enforcement **in addition** to GitHub CI:

1. **Mandatory `te-repo-gate` checks:** Internal agents MUST install repository hooks (`te-repo-gate install-hooks`) and pass `te-repo-gate check --level pr --packet <packet.json>` (gates `G0`–`G5`, including independent non-author review `G4`) before opening a PR.
2. **No direct pushes to default branches:** Direct commits or pushes to `main`/`master` are blocked (`G0`). Work on feature branches (`agent/<taskId>` or `halo/<taskId>`) only.
3. **No unapproved merges or releases:** Merging, tagging, or publishing requires a SHA-bound `G6` owner approval receipt from `@JoshuaPinckard` (`te-repo-gate assess` -> owner review -> `G6`).
4. **Stop instead of looping:** After 2 failed verification/gate attempts, emit `STOP_AND_ESCALATE` and hand off cleanly.

---

## Public Boundary, Privacy & Licensing Standards

Every contribution to a public `ToolsEnabled` repository must meet these non-negotiable standards:

- **Zero secrets or credentials:** Never commit API keys, OAuth tokens, passwords, cookies, private keys, or `.env` files.
- **Zero personal or private environment data:** Never commit local home-directory paths, personal email addresses, private hostnames, or private/CGNAT network IP addresses.
- **Respect public vs. server-side boundaries:** Public repositories contain only public open-source / source-available code. Never include proprietary server-side orchestration internals, model weights, or unreleased enterprise-only components. Refer to TECI only as the model available via the public API.
- **Minimal dependencies:** Do not add new runtime dependencies, modify lockfiles, or commit binary blobs unless explicitly approved in the issue or task packet.
- **Licensing:** Each repository's `LICENSE` file governs contributions (`FSL-1.1-MIT` for `ToolsEnabled/teharness`; `MIT` for standalone open-source repositories unless otherwise noted). By submitting a PR, you agree that your contribution is licensed under that repository's license.
- **Attribution:** Reference the Task Packet ID or Issue number in commit messages and follow any `Co-authored-by` trailer policy specified in the task packet.

---

## Security & Support

- **Security vulnerabilities:** Report privately per [`SECURITY.md`](SECURITY.md) (`security@toolsenabled.ai` or GitHub Private Vulnerability Reporting). Never test against live hosted servers.
- **Questions or help:** See [`SUPPORT.md`](SUPPORT.md) or email `support@toolsenabled.ai`.
