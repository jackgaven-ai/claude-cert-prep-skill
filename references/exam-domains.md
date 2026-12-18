# Claude Certification Exam Domains & High-Frequency Traps

## 1. CCAR-F (Claude Certified Architect — Foundations)
- **Format**: 60 questions, 120 minutes, 720 / 1,000 passing score
- **Domain Weights**:
  - **Agentic Architecture & Orchestration (27%)**: `stop_reason` loop termination (`end_turn` vs. `tool_use` vs. `max_tokens`), subagent context isolation, deterministic `PreToolUse` / `PostToolUse` hooks vs. soft `CLAUDE.md` rules, multi-agent coordinator/worker patterns.
  - **Tool Design & MCP Integration (20%)**: Concise, non-overlapping tool descriptions; returning actionable `isError: true` recovery messages instead of raw stack traces; `tool_choice` modes (`auto`, `any`, `tool`); MCP resource vs. tool boundaries.
  - **Claude Code Configuration & Workflows (20%)**: `CLAUDE.md` scope hierarchy (enterprise, project, local), `.claude/rules/` path-scoped rules, custom skills & slash commands, headless CI/CD (`claude -p`), parallel worktree workflows.
  - **Prompt Engineering & Structured Output (20%)**: Forced schema extraction via `tool_use`, XML tag delimiters for untrusted inputs, few-shot edge-case calibration, multi-step verification & self-critique.
  - **Context Management & Reliability (13%)**: Progressive disclosure, compaction before context saturation, prompt caching breakpoints (`cache_control`), confidence thresholds and human escalation gates.

## 2. CCAR-P (Claude Certified Architect — Professional)
- **Format**: 70 questions, 120 minutes, 720 / 1,000 passing score (revised Dec 7, 2026)
- **Focus Areas**: Enterprise governance, multi-team Claude deployments, cost/latency trade-offs (prompt caching, batch API, model routing between Haiku/Sonnet/Opus), security boundaries, auditability, evaluation harnesses, and production incident recovery.

## 3. CCDV-F (Claude Certified Developer — Foundations)
- **Format**: 70 questions, 120 minutes, 720 / 1,000 passing score (revised Dec 7, 2026)
- **Focus Areas**: Messages API, streaming, extended thinking, tool-use implementation, Agent SDK basics, Claude Code developer workflows, and structured JSON/schema validation.

## 4. CCAO-F (Claude Certified AI Operator — Foundations)
- **Format**: 70 questions, 120 minutes, 720 / 1,000 passing score (revised Dec 7, 2026)
- **Focus Areas**: Everyday workflow design with Claude, Projects & Artifacts, prompt iteration, document analysis, verification habits, and safe human-in-the-loop review.

## Common Exam Anti-Patterns (Distractor Signals)
1. **Using a prompt rule for a hard security/compliance invariant**: Whenever a scenario requires *guaranteed* blocking (e.g., preventing writes to production or redacting PII), prefer programmatic hooks or permission boundaries over `CLAUDE.md` prose.
2. **Dumping full raw transcripts between agents**: Subagents should receive scoped task briefs and return concise structured summaries to avoid context bloat.
3. **Treating `tool_use` errors as fatal**: Return structured error context (`isError: true`) so the model can self-correct parameters on the next turn.
