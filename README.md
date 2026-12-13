# ToolsEnabled/.github

Organization profile, default community health files, reusable CI gates, and small-agent (`<35B`) contribution rails for **ToolsEnabled** open-source repositories.

## Contents

- `profile/README.md` — Organization profile page and product index.
- `CONTRIBUTING.md` — Contribution guide for external human/AI contributors and internal ToolsEnabled agents.
- `AGENTS.md` — Compact (`<120` lines) operating contract for coding agents working in ToolsEnabled repos.
- `SMALL-AGENT-PLAYBOOK.md` — Step-by-step recipe for sub-35B local agents executing bounded task packets.
- `CODEOWNERS` — Canonical owner approval routing (`* @JoshuaPinckard`).
- `PULL_REQUEST_TEMPLATE.md` — Machine-parseable PR template with contributor type, task ID, verification proof, boundary checks, and owner assessment section.
- `ISSUE_TEMPLATE/` — Issue forms (`small-agent-task.yml`, `bug_report.yml`, `feature_request.yml`, `config.yml`).
- `schemas/task-packet.schema.json` — Canonical v1.0.0 schema for bounded agent task packets.
- `.github/workflows/contribution-gate.yml` — Reusable fork-safe pull request gate workflow.
- `workflow-templates/contribution-gate.yml` — Thin per-repository caller workflow template.
- `SECURITY.md` & `SUPPORT.md` — Responsible disclosure and support routes.

## GitHub Inheritance Note

GitHub automatically inherits `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md`, `PULL_REQUEST_TEMPLATE.md`, `ISSUE_TEMPLATE/*`, and `workflow-templates/*` for org repositories that do not override them.

GitHub does **not** automatically inherit `CODEOWNERS`, `AGENTS.md`, or `.github/workflows/*` across repositories. Active repositories should maintain repo-local copies of `.github/CODEOWNERS`, `AGENTS.md`, and the thin `.github/workflows/contribution-gate.yml` caller workflow.
