# Sample Scenario Questions & Rationales

## Scenario 1: Deterministic Policy Enforcement (CCAR-F — Domain 1 & 3)
**Scenario:**
Your engineering team uses Claude Code across a monorepo. Compliance requires that Claude **never** modifies files inside `infra/prod/` during automated refactoring runs, even if a user prompt or repository issue asks it to update deployment configs. How should you enforce this constraint?

- **A.** Add `"Never edit files under infra/prod/"` to the root `CLAUDE.md` in uppercase.
- **B.** Configure a `PreToolUse` hook that inspects target file paths on `Write` / `Edit` calls and exits with a blocking error if the path matches `infra/prod/`.
- **C.** Ask the model to verify its own diff in a follow-up prompt before committing.
- **D.** Remove `infra/prod/` from the git repository before running Claude Code.

**Correct Answer:** **B**
- **Why B is correct:** `PreToolUse` hooks are deterministic programmatic controls that execute before any file mutation occurs, guaranteeing enforcement regardless of prompt wording or context length.
- **Why A & C fail:** Both rely on probabilistic model compliance, which can be overridden by long context, conflicting instructions, or prompt injection.
- **Why D fails:** Destructive workaround that breaks repository integrity and CI workflows.

---

## Scenario 2: Tool Error Recovery (CCAR-F / CCDV-F — Domain 2)
**Scenario:**
An agent calls a `lookup_customer` MCP tool with an invalid date format (`12/18/2026` instead of ISO-8601 `2026-12-18`). What should the MCP server return to maximize single-run recovery?

- **A.** Throw an unhandled HTTP 500 exception and terminate the agent loop.
- **B.** Return `isError: true` with a concise message: `"Invalid date format '12/18/2026'. Expected ISO-8601 YYYY-MM-DD (e.g., 2026-12-18)."`
- **C.** Return an empty JSON object `{}` with `isError: false`.
- **D.** Retry the exact same payload 5 times inside the tool handler.

**Correct Answer:** **B**
- **Why B is correct:** Returning `isError: true` with an actionable format hint lets Claude self-correct the argument on the next turn without wasting retries or failing silently.
- **Why A, C & D fail:** A aborts prematurely; C hides the error and causes hallucinated downstream reasoning; D repeats the same invalid input.

---

## Scenario 3: Context Efficiency in Multi-Agent Research (CCAR-F — Domain 1 & 5)
**Scenario:**
A coordinator agent spawns three subagents to inspect 40 log files, a database schema, and recent PR diffs. After 6 turns, the coordinator hits context degradation. What architectural change best prevents this?

- **A.** Pass the entire raw output of all 40 log files back to the coordinator so it has full visibility.
- **B.** Have each subagent return a compact, schema-validated summary (key findings, file paths, and confidence) instead of raw logs.
- **C.** Disable `stop_reason` checks and force `max_tokens` to the maximum on every turn.
- **D.** Merge all subagents into a single prompt with no tool boundaries.

**Correct Answer:** **B**
- **Why B is correct:** Context isolation is the primary reason to use subagents; returning distilled structured findings prevents lost-in-the-middle degradation in the coordinator.

---

> Want 20+ timed scenario questions per track with 100–1,000 scaled scoring? Try the [Free Claude Practice Test (No Sign-Up)](https://aicertexams.com/free-claude-practice-test-no-signup) or [Scenario Questions Strategy Guide](https://aicertexams.com/blog/claude-exam-scenario-questions-strategy).
