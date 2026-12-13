# AGENTS.md — ToolsEnabled Repository Operating Rules

Read this entire file before editing anything. Every rule applies to all coding agents, especially local and sub-35B models.

## 6-Step Execution Loop

1. **Read first:** Read the Task Packet (or Issue), `README.md`, and any repo files needed to understand the code under test (edit ONLY `allowedPaths`).
2. **Branch safely:** Create a feature branch (`git checkout -b agent/<taskId>`). NEVER commit or push directly to `main` or `master`.
3. **Edit inside scope:** Modify ONLY files matching `allowedPaths`. Stay within `maxFiles` and `maxChangedLines`.
4. **Verify deterministically:** Run every command in `verifyCommands` locally. Every command MUST exit `0`.
5. **Gate & hygiene check:** Review `git diff` against the Forbidden Boundaries below and run the HALO preflight check (`POST https://toolsenabled.ai/api/halo/desk/preflight`). Internal ToolsEnabled agents MUST also pass `te-repo-gate check --level pr --packet <(curl -sS https://toolsenabled.ai/api/halo/task-packets/<taskId>) --for-small-agent`.
6. **Deliver & stop:** Commit with the Task ID/Issue ID, fill out `PULL_REQUEST_TEMPLATE.md`, open a PR, and STOP for `@JoshuaPinckard` assessment and approval.

## Strict Scope Budgets

| Tier | Max Files | Max Changed Lines (`+` and `-`) | Max Verify Commands | Max Repair Attempts |
| --- | ---: | ---: | ---: | ---: |
| `starter-sub35b` | `<= 5` | `<= 250` | `<= 3` | `2` |
| `standard` | per packet (default `<= 12`) | per packet (default `<= 600`) | per packet | `2` |
| `frontier` | per packet | per packet | per packet | `3` |

If a Task Packet specifies tighter limits than this table, the Task Packet always wins.

## Forbidden Files & Boundaries (Zero Exceptions)

- **Forbidden paths:** NEVER edit any path matching `forbiddenPaths` (it overrides `allowedPaths`), nor `.github/workflows/*`, `CODEOWNERS`, `LICENSE`, `SECURITY.md`, lockfiles, or binary files unless explicitly allowed by the Task Packet.
- **Zero secrets:** NEVER write API keys, tokens, passwords, cookies, private keys, or credential files.
- **Zero personal or private data:** NEVER write local user home paths, personal email addresses, private hostnames, or private/CGNAT IP addresses into tracked files, tests, or commit messages.
- **Zero closed-source internals:** Public repos MUST NOT include proprietary server-side orchestration internals, model weights, routing formulas, or unreleased enterprise features. Refer to TECI only as the model called through the public API.
- **Zero unrequested dependencies:** Do not add packages or modify lockfiles unless explicitly requested in the Task Packet.
- **Zero unauthorized git/release actions:** NEVER push to `main`/`master`, force-push, delete branches, merge PRs, create releases, or publish packages. All merges and releases require `@JoshuaPinckard` owner approval.
- **Zero automated browsers against owner/user machines:** Do not launch headless or automated Firefox/browser binaries outside explicit repo sandbox test harnesses.

## Mandatory Verification Rules

- Run the exact `verifyCommands` listed in the Task Packet (or repository `README.md` / `CONTRIBUTING.md`).
- Never skip, delete, weaken, or mock out existing tests to make a check pass.
- Record the exact verification command(s) and exit status in the PR description.
- Internal ToolsEnabled agents must also run `te-repo-gate` and obtain an independent non-author `G4` review before marking a PR ready.

## Hard STOP Conditions (`STOP_AND_ESCALATE`)

STOP immediately and report cleanly instead of guessing or looping if ANY of these occur:

1. Completing the task requires touching a file outside `allowedPaths` or inside `forbiddenPaths`.
2. Your diff exceeds `maxFiles` or `maxChangedLines` and cannot be trimmed cleanly.
3. A verify command or gate check still fails after **2 consecutive repair attempts**.
4. A hygiene, privacy, license, or boundary check fails and you are unsure how to resolve it cleanly.
5. Task requirements conflict with existing tests, repository contracts, or security policies.

When stopping, do NOT commit broken changes and do NOT open a PR. Emit a short report with:
`Task ID`, `Status: STOP_AND_ESCALATE`, `Trigger`, `Exact Command/Error`, and `Files Touched`.

For the step-by-step sub-35B execution recipe, see [`SMALL-AGENT-PLAYBOOK.md`](SMALL-AGENT-PLAYBOOK.md).
