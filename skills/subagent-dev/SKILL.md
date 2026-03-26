---
name: subagent-dev
description: Subagent-driven development for OpenClaw using sessions_spawn. Dispatches specialized sub-agents for implementation tasks with two-stage review (spec compliance + code quality). Use when breaking down complex coding tasks that need multiple perspectives or specialized expertise.
---

# Subagent-Driven Development

Orchestrates specialized sub-agents via `sessions_spawn` for complex implementation tasks with two-stage review (spec compliance → code quality).

## When to Use

**Use for:** Multi-file features >15 min, unfamiliar codebases, quality-critical implementations
**Don't use for:** Single-file changes, prototypes, hotfixes, exploratory coding

## Process Flow

1. **Plan** - Validate specs, select agent, create tracking file
2. **Implement** - Dispatch specialist sub-agent, monitor progress  
3. **Review A** - Spec compliance (claude-sonnet): COMPLIANT/NON_COMPLIANT_FIXABLE/NON_COMPLIANT_REDESIGN
4. **Review B** - Code quality (claude-opus): APPROVED/APPROVED_WITH_NOTES/NEEDS_REFACTOR
5. **Integrate** - Merge, verify, update tracking, document

## Wave Execution (Parallel Dispatch)

When a plan has multiple independent tasks, group them into waves for parallel execution:

1. **Build dependency graph** — For each task, identify which other tasks it depends on (shared files, data flow, API contracts)
2. **Group into waves** — Tasks with no unmet dependencies go in the current wave. Tasks depending on incomplete work go in later waves.
3. **Execute waves** — Within a wave, dispatch all tasks in parallel via `sessions_spawn`. Wait for all to complete before starting next wave.
4. **Sequential fallback** — If tasks touch the same files or have tight coupling, force them sequential even within a wave.

```
Wave 1 (parallel):  Task 1 (types/models) + Task 2 (utils/helpers)
Wave 2 (parallel):  Task 3 (API, needs Task 1) + Task 4 (hooks, needs Task 1)  
Wave 3 (sequential): Task 5 (UI, needs Task 3 + Task 4)
```

**Dependency signals:**
- Creates file that another task modifies → dependency
- Imports from another task's output → dependency  
- No shared files or imports → independent, same wave

**After each wave completes:** Run two-stage review on all wave outputs before proceeding to next wave. This catches integration issues early.

## Agent Roster Integration

Use these specialized agents from our existing roster:

| Domain | Agent | Model Recommendation |
|--------|--------|---------------------|
| React/Vite/Next.js frontend | Pixel | claude-sonnet |
| API/Backend/Supabase | Forge | claude-sonnet | 
| DevOps/CI/CD | Pipeline | claude-sonnet |
| Security auditing | Sentinel | claude-opus |
| Code architecture review | (generic) | claude-opus |
| Spec compliance review | (generic) | claude-sonnet |

## Implementation Statuses

Sub-agents must report one of these statuses:

- **DONE** - Task completed successfully, all tests pass
- **DONE_WITH_CONCERNS** - Completed but flagged potential issues
- **NEEDS_CONTEXT** - Blocked waiting for clarification or additional info
- **BLOCKED** - Cannot proceed due to external dependencies or architectural issues

## Model Profiles

| Profile | Planning/Review | Execution | Verification |
|---------|----------------|-----------|-------------|
| Quality | claude-opus | claude-opus | claude-sonnet |
| Balanced (default) | claude-opus | claude-sonnet | claude-sonnet |
| Budget | claude-sonnet | claude-sonnet | claude-sonnet |

Use balanced by default. Escalate to quality for architecture-heavy work. Use budget for mechanical bulk tasks (rename, format, boilerplate).

## Example Workflow

```bash
# 1. Initial task breakdown
USER: "Add user authentication to the React app with Supabase"

# 2. Plan creation (via implementation-planning skill)
PLAN: auth-feature-plan.md with 8 bite-sized tasks

# 3. Dispatch implementer
SPAWN: agent=Pixel, model=claude-sonnet, task="Implement auth components"
STATUS: DONE (20 files changed, tests added)

# 4. Spec compliance review  
SPAWN: agent=generic, model=claude-sonnet, task="Review auth against requirements"
RESULT: COMPLIANT (all user stories satisfied)

# 5. Code quality review
SPAWN: agent=generic, model=claude-opus, task="Review auth implementation quality"  
RESULT: APPROVED_WITH_NOTES (suggested performance improvements)

# 6. Integration
VERIFY: npm run build && npm test
UPDATE: auth-feature-plan.md (mark TODOs complete)
COMMIT: "feat: add Supabase authentication system"
```

## Task Tracking

Create a plan file for each major feature:

```markdown
# Feature: User Authentication
## TODO Progress
- [x] Set up Supabase auth config
- [x] Create login/signup components  
- [x] Add auth state management
- [x] Protect private routes
- [ ] Add password reset flow
- [ ] Write integration tests

## Sub-Agent Dispatches
1. Pixel (DONE) - Core auth implementation
2. Review Agent (COMPLIANT) - Spec validation  
3. Quality Agent (APPROVED) - Code review
```

## Quality Gates

**Never skip these checkpoints:**

1. **Pre-implementation** - Clear spec, identified files, success criteria defined
2. **Post-implementation** - All tests pass, builds succeed  
3. **Spec compliance** - External review confirms requirements met
4. **Code quality** - Independent review of implementation patterns
5. **Integration** - Changes merged and verified in target environment

## Error Handling

- **NEEDS_CONTEXT** → Provide info immediately or escalate to human
- **BLOCKED** → Identify dependency, resolve autonomously or escalate  
- **Review failures** → Return to implementer with specific gaps

## Triggers

"implement this feature", "build this component", "add functionality for", "create a system that"

## Red Flags

- Sub-agent >30 min → check progress
- Multiple BLOCKED → architectural issue, escalate
- >3 review cycles → spec/implementation problem  
- Tests fail after DONE → inadequate verification

## Gotchas

- **Sub-agents can't see each other's output mid-wave** — design tasks to be truly independent, no shared state during parallel execution
- **sessions_spawn timeout defaults may be too short for complex tasks** — use runTimeoutSeconds: 300+ for architecture-heavy or multi-file work
- **If sub-agent reports BLOCKED, escalate model before retrying same task with same model** — same agent + same model = same failure
- **Two-stage review adds ~2 min per task** — skip for trivial changes if the user says "just ship it" and time pressure is high