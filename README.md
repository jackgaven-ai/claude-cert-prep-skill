# claude-cert-prep-skill

[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-SKILL.md-d97757?style=flat)](./SKILL.md)
[![Exams Covered](https://img.shields.io/badge/Exams-CCAR--F%20%7C%20CCAR--P%20%7C%20CCDV--F%20%7C%20CCAO--F-1f1e1d?style=flat)](#certification-tracks-overview)
[![Updated](https://img.shields.io/badge/Updated-Dec%202026%20Blueprint-2ea44f?style=flat)](./references/december-2026-changes.md)

An open-source Claude Agent Skill (`SKILL.md` + reference blueprints) that turns Claude Code or any Agent Skills-compatible assistant into a **Claude Certification study planner, domain-weight coach, and scenario-question trainer**.

---

## Why This Skill Exists

Anthropic's Claude Certification exams do not test isolated API trivia. They test **architectural judgment under constraints**—multi-turn agent loops, deterministic hooks vs. probabilistic prompts, MCP tool-design boundaries, context compaction, and production governance—using long scenario stems with a **120-minute** clock and a **720 / 1,000** scaled passing score.

This skill equips your coding assistant with:
- Exact exam formats, domain weights, and passing criteria across **CCAR-F**, **CCAR-P**, **CCDV-F**, and **CCAO-F**
- Updated **December 7, 2026** blueprint changes (rewritten domains for CCAR-P, CCDV-F, and CCAO-F)
- Structured 4-week study plans tailored to your weakest domains
- Scenario-question coaching with option-by-option rationales (including sample scenarios in [`references/sample-scenarios.md`](./references/sample-scenarios.md))

---

## Certification Tracks Overview

| Exam Code | Certification Title | Level | Duration | Pass Score | List Fee | Target Audience |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CCAO-F** | Claude Certified AI Operator — Foundations | Foundations | 120 min | 720 / 1,000 | $99 | Analysts, PMs, and operators using Claude for workflows & analysis |
| **CCDV-F** | Claude Certified Developer — Foundations | Foundations | 120 min | 720 / 1,000 | $125 | Developers building with Claude API, Agent SDK, and Claude Code |
| **CCDV-P** | Claude Certified Developer — Professional | Professional | 120 min | 720 / 1,000 | $175 | Engineers running production Claude systems |
| **CCAR-F** | Claude Certified Architect — Foundations | Foundations | 120 min | 720 / 1,000 | $125 | Solution architects designing Claude-integrated applications |
| **CCAR-P** | Claude Certified Architect — Professional | Professional | 120 min | 720 / 1,000 | $175 | Senior architects & tech leads governing enterprise AI systems |

> For step-by-step registration requirements (Claude Partner Network eligibility & Pearson VUE booking), see the [Claude Certification Registration Guide](https://aicertexams.com/claude-certification-registration) and [Scoring & Explanations Breakdown](https://aicertexams.com/claude-exam-scoring-and-explanations).

---

## Core Exam Domains (CCAR-F Reference Blueprint)

| Domain | Weight | Key Topics Tested |
| :--- | :---: | :--- |
| **1. Agentic Architecture & Orchestration** | **27%** | Agentic loops, `stop_reason` handling, subagent isolation, session state, programmatic hooks vs. prompt instructions |
| **2. Tool Design & MCP Integration** | **20%** | Tool descriptions & schema boundaries, structured error recovery (`isError`), MCP server scoping, `tool_choice` |
| **3. Claude Code Configuration & Workflows** | **20%** | `CLAUDE.md` hierarchy, `.claude/rules/`, custom slash commands, CI/CD (`-p` non-interactive mode), git worktrees |
| **4. Prompt Engineering & Structured Output** | **20%** | Explicit XML/JSON schemas, `tool_use` forced extraction, few-shot calibration, self-critique & verification loops |
| **5. Context Management & Reliability** | **13%** | Lost-in-the-middle mitigation, compaction strategies, prompt caching, confidence thresholds & human handoffs |

Detailed breakdowns for **CCAR-P**, **CCDV-F**, and **CCAO-F** are included in [`references/exam-domains.md`](./references/exam-domains.md).

---

## Repository Structure

```text
claude-cert-prep-skill/
├── README.md
├── SKILL.md                              # Core Agent Skill definition
└── references/
    ├── exam-domains.md                   # Domain weights & high-frequency traps across tracks
    ├── december-2026-changes.md          # Dec 7, 2026 blueprint updates (CCAR-P, CCDV-F, CCAO-F)
    └── sample-scenarios.md               # Original scenario questions with full rationales
```

---

## Installation & Quick Start

### Option 1: Install into Claude Code (Project or Personal)

```bash
# Personal skill (available across all projects)
mkdir -p ~/.claude/skills/claude-cert-prep
git clone https://github.com/jackgaven-ai/claude-cert-prep-skill.git ~/.claude/skills/claude-cert-prep
```

Or install only for a specific workspace:

```bash
mkdir -p .claude/skills/claude-cert-prep
git clone https://github.com/jackgaven-ai/claude-cert-prep-skill.git .claude/skills/claude-cert-prep
```

### Example Prompts to Use with This Skill

- *"Build me a 4-week CCAR-F study schedule assuming 8 hours/week, prioritizing Agentic Architecture and MCP."*
- *"Quiz me with 5 scenario-based CCDV-F questions on tool error handling and Claude Code hooks, and explain why each distractor is wrong."*
- *"What changed in the December 2026 CCAR-P blueprint compared to the previous version?"*

---

## Recommended Study & Practice Resources

- **[Claude Certification Learning Path](https://aicertexams.com/learn)** — Structured domain-by-domain curriculum across all Claude tracks
- **[Free Claude Practice Test (No Sign-Up)](https://aicertexams.com/free-claude-practice-test-no-signup)** — Instant browser-based diagnostic questions with zero account required
- **[Timed Practice Exam Simulator](https://aicertexams.com/claude-certification-practice-test)** — Scenario-based practice with 100–1,000 scaled scoring and domain diagnostics
- **[CCAR-F Study Guide](https://aicertexams.com/claude-certified-architect-study-guide)** — Deep-dive domain weights, architecture patterns, and exam strategies
- **[CCDV-F Developer Prep](https://aicertexams.com/claude-certified-developer)** — Developer track focus areas for Claude API, Agent SDK, and Claude Code
- **[December 2026 Exam Format & Domain Updates](https://aicertexams.com/claude-certification-exam-changes-december-2026)** — Full changelog for CCAR-P, CCDV-F, and CCAO-F

---

## License

MIT
