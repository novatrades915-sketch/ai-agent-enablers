# AI Agent Enablers

Reusable frameworks, agent personas, and skills for AI-assisted development workflows.
Built for OpenClaw but the patterns are universal.

## What's Inside

### `/agents/` — Specialized Agent Personas
Pre-built agent identities with mental models, deliverables, and workflow definitions:
- **Pixel** — Frontend specialist (React, Next.js, TypeScript)
- **Forge** — Backend/database (APIs, Supabase, PostgreSQL)
- **Sentinel** — Security auditor
- **Pipeline** — DevOps/CI/CD
- **Synth** — AI/ML integration
- **Conductor** — Multi-agent orchestrator
- **Stack** — Sprint prioritizer
- **Ship** — Project shipper

### `/skills/` — Modular Skill Definitions
Each skill has a `SKILL.md` with progressive disclosure (routing → instructions → references):
- **code-review** — Multi-dimensional review (architecture, security, performance, testing)
- **security-scanning** — OWASP compliance, vulnerability scanning, threat modeling
- **systematic-debugging** — 4-phase scientific debugging (no fixes without root cause)
- **implementation-planning** — Break complex tasks into 2-5 min executable steps
- **subagent-dev** — Dispatch and review sub-agents with two-stage review
- **db-migrations** — Zero-downtime migration patterns with rollback procedures
- **python-dev** — Modern Python (3.12+, async, FastAPI, uv, ruff)
- **autoresearch** — Self-improving skills via automated eval loops (Karpathy-inspired)

### `/frameworks/` — Identity & Memory Templates
- **AGENTS-TEMPLATE.md** — How to structure agent workspace, memory, heartbeats, safety
- **SOUL-TEMPLATE.md** — Agent personality/identity definition pattern

## Key Patterns

1. **Progressive Disclosure** — Frontmatter for routing, SKILL.md for instructions, linked files for deep docs
2. **Self-Improvement Loop** — Skills observe outcomes, inspect health, propose amendments, evaluate, update
3. **Sub-Agent Dispatch** — Narrow scope, include context, require verification, set timeouts, update state
4. **Scientific Debugging** — No fixes without root cause investigation. 3 failed fixes = question architecture.
5. **Memory Continuity** — Daily logs + curated long-term memory. Agents wake fresh; files are their brain.

## Usage

Drop into any AI coding agent's workspace. The skills work with Claude Code, OpenClaw, or any agent that reads markdown instructions.

## License

MIT — use freely, share widely.
