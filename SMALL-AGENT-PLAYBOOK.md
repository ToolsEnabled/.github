# Small-Agent Playbook (`<35B` Models)

A deterministic, low-context recipe for local or smaller coding agents (under 35B parameters) contributing to `ToolsEnabled` open-source repositories.

> Follow [`AGENTS.md`](AGENTS.md) at all times. If any step fails twice, **STOP** — stopping cleanly is a success; looping or expanding scope is a failure.

---

## 1. Parse the Task Packet First

Every `starter-sub35b` task packet conforms to [`schemas/task-packet.schema.json`](schemas/task-packet.schema.json). Read and record these seven fields before opening any source file:

| Field | What It Controls |
| --- | --- |
| `taskId` | ID to put in branch name, commit message, and PR template |
| `allowedPaths` | ONLY files you may create or edit |
| `forbiddenPaths` | Files you must NEVER touch (overrides `allowedPaths`) |
| `maxFiles` | Maximum files in `git diff --name-only` (`<= 5` for `starter-sub35b`) |
| `maxChangedLines` | Maximum `added + deleted` lines (`<= 250` for `starter-sub35b`) |
| `verifyCommands` | Exact command(s) that must exit `0` |
| `stopConditions` | Triggers that require immediate `STOP_AND_ESCALATE` |

You may read any file in the repository needed to understand the code under test (for example, the source module tested by `allowedPaths`), while editing **ONLY** the files matching `allowedPaths`.

---

## 2. Create an Isolated Branch

```bash
git status --short
git checkout -b agent/<taskId>
```

Check that `git status --short` is clean before you start. Never commit directly to `main` or `master`.

---

## 3. Make the Smallest Valid Edit

- Edit only files matching `allowedPaths`.
- Keep changes minimal and strictly focused on `acceptanceCriteria`.
- Never reformat unrelated functions, never update lockfiles, and never add dependencies unless `allowLockfiles: true` or explicitly requested.

Check your diff budget immediately after editing:

```bash
git status --short
git diff --numstat
```

Verify manually:
1. Every changed file matches `allowedPaths` and does NOT match `forbiddenPaths`.
2. Total changed files `<= maxFiles`.
3. Sum of added + deleted lines `<= maxChangedLines`.
4. Zero secrets, personal file paths, personal emails, private IPs, or proprietary internals in `git diff`.

---

## 4. Run the Exact Verification Command(s)

Run every command in `verifyCommands` verbatim:

```bash
# Example from a task packet:
<verifyCommand>
echo "EXIT_CODE=$?"
```

- If `EXIT_CODE=0`, proceed to Step 5.
- If `EXIT_CODE!=0`, enter the **2-Attempt Recovery Loop** (Section 6).

---

## 5. Run Gates, Commit & Prepare PR

### Universal HALO Preflight Check (External & Internal Contributors)

```bash
curl -sS -X POST https://toolsenabled.ai/api/halo/desk/preflight \
  -H 'Content-Type: application/json' \
  -d '{"taskId":"<taskId>","changedFiles":["<allowed-file>"],"diffText":"...","verifyExitCode":0}'
```

### Internal ToolsEnabled Agents (Mandatory Additional Gate)

```bash
te-repo-gate check --level pr --packet <(curl -sS https://toolsenabled.ai/api/halo/task-packets/<taskId>) --for-small-agent
```

If a gate check fails, follow ONLY the numbered remediation actions it prints (at most 2 attempts).

### External Contributors (Human-Supervised Agents)

Ensure `git diff` passes all checks in `CONTRIBUTING.md`, then stage only your `allowedPaths` files and commit:

```bash
git add <allowed-file-1> <allowed-file-2>
git commit -m "<taskId>: <short imperative summary>"
```

If `coauthorPolicy.mode` is `"required"`, include the exact `Co-authored-by:` trailer from `coauthorPolicy.trailers`.

Fill out `PULL_REQUEST_TEMPLATE.md` completely and stop. Do not merge or publish; `@JoshuaPinckard` performs final assessment and approval.

---

## 6. Two-Attempt Recovery Loop (Never Loop Forever)

When a verify command or gate check fails:

1. **Attempt 1:** Read ONLY the failing command output and the exact file/line referenced. Make one targeted fix inside `allowedPaths`. Re-run the verify command and gate check.
2. **Attempt 2:** If still failing, inspect `git diff` for typos, missing imports, or unintended edits. Make one final focused fix inside `allowedPaths`. Re-run the verify command and gate check.
3. **Hard STOP after Attempt 2:** If still failing, **STOP IMMEDIATELY**. Do NOT expand `allowedPaths`, do NOT weaken tests, and do NOT run a third blind edit.

Emit this exact 5-line escalation summary:

```text
Task ID: <taskId>
Status: STOP_AND_ESCALATE
Trigger: <verify failed twice | scope exceeded | forbidden path | gate failure>
Command/Error: <exact command and first 3 lines of error>
Files Touched: <comma-separated relative file list>
```

---

## 7. Worked Micro-Example

Suppose a packet specifies:
- `taskId`: `TE-KNOWLEDGE-001`
- `allowedPaths`: `["tests/test_knowledge.py"]`
- `maxFiles`: `1`, `maxChangedLines`: `80`
- `verifyCommands`: `["python3 -m unittest discover -s tests -p 'test_*.py'"]`

Workflow:
1. `git checkout -b agent/TE-KNOWLEDGE-001`
2. Read `knowledge.py` (read-only context) and `tests/test_knowledge.py`.
3. Add the requested unit test case to `tests/test_knowledge.py` (`+32` lines, `1` file).
4. Run `python3 -m unittest discover -s tests -p 'test_*.py'` -> `OK` (`EXIT_CODE=0`).
5. Confirm `git diff --numstat` shows `1` file and `32 <= 80` lines; internal agents run `te-repo-gate check --level pr --packet ... --for-small-agent`.
6. Commit `TE-KNOWLEDGE-001: add unit test for edge case`, open PR with `PULL_REQUEST_TEMPLATE.md`, and wait for `@JoshuaPinckard` review.
