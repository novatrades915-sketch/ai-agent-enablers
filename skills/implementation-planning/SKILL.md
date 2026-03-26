---
name: implementation-planning
description: Break complex coding tasks into bite-sized 2-5 minute implementation steps with exact file paths, code snippets, and verification commands. Creates executable plans saved to project directories with task structure, architecture overview, and scope validation.
---

# Implementation Planning

Breaks complex specs into bite-sized 2-5 minute tasks with exact file paths, complete code snippets, and verification commands. Assume implementer has zero context.

## When to Use

**Use for:** Multi-file features, tasks >15 min, team handoffs  
**Don't use for:** Single-file changes, prototypes, hotfixes

## Phase 0: Discuss (Surface Gray Areas)

Before writing the plan, systematically identify and resolve ambiguities. The type of questions depends on what's being built:

**Frontend/Visual features:**
- Layout approach (grid vs list vs cards)
- Responsive breakpoints
- Empty states, loading states, error states
- Interaction patterns (modals, drawers, inline)
- Animation/transition expectations

**API/Backend:**
- Response format and error codes
- Auth requirements per endpoint
- Rate limiting, pagination approach
- Validation rules and edge cases
- Logging and monitoring needs

**Data/Database:**
- Schema decisions (types, constraints, indexes)
- Migration strategy (zero-downtime?)
- RLS policies needed
- Seed data requirements

**Infrastructure:**
- Environment variables needed
- Deploy target and process
- CI/CD requirements
- Performance targets

**Process:**
1. Categorize the work (frontend, backend, data, infra, or mixed)
2. Ask 3-5 targeted questions for the relevant categories — one at a time
3. For each answer, note the decision
4. Save decisions to the plan header as "Decisions" section
5. Only proceed to planning once gray areas are resolved

If the human says "just use defaults" or "your call" — make reasonable choices, document them in the plan, and proceed.

## Planning Template

### Header (Required)
```markdown
# Feature: [Name]
**Goal:** [One sentence objective]
**Architecture:** [High-level approach] 
**Tech Stack:** [Languages, frameworks, tools]

## File Structure
[Map existing + new files before task breakdown]

## Scope Validation
- [ ] Single subsystem? (If no → split into separate plans)
- [ ] Clear success criteria?
- [ ] Dependencies identified?
```

### Task Structure (Required)
```markdown
## Task [N]: [Action] 
**Time:** 2-5 minutes
**Files:** [exact paths]

### Steps
- [ ] [Specific action with expected outcome]
- [ ] [Complete code snippet if applicable]
- [ ] [Verification command with expected output]

### Code
```[language]
[Complete, copy-pasteable code]
```

### Verify
```bash
[Exact command]
# Expected: [specific output]
```
```

## Core Principles

**Assume implementer has:**
- Zero codebase context
- Questionable taste
- Ability to follow exact instructions

**Each task must include:**
- Exact file paths (no "update the auth file")
- Complete code snippets (no "add similar logic")
- Verification commands with expected output
- 2-5 minute completion time

## Planning Process

### 1. Architecture First
```markdown
**Goal:** Add user authentication
**Architecture:** JWT tokens + Supabase auth + React context
**Tech Stack:** React 18, Supabase, TypeScript, Vite
```

### 2. Map File Structure
```markdown
## Current Files
src/
  components/
    App.tsx
  utils/
  
## New Files (to create)
src/
  components/
    auth/
      LoginForm.tsx
      SignupForm.tsx
    AuthProvider.tsx
  hooks/
    useAuth.ts
  types/
    auth.ts
```

### 3. Scope Check
- Single subsystem? ✅ (auth only)
- Multiple subsystems? → Split plans
- Clear success criteria? ✅ 
- Dependencies mapped? ✅

### 4. Task Decomposition
Break into 2-5 minute tasks:

```markdown
## Task 1: Create Auth Types
**Time:** 2 minutes  
**Files:** src/types/auth.ts

### Steps
- [ ] Create auth type definitions
- [ ] Export User interface
- [ ] Export AuthState interface

### Code
```typescript
export interface User {
  id: string;
  email: string;
  name?: string;
}

export interface AuthState {
  user: User | null;
  loading: boolean;
  error: string | null;
}
```

### Verify
```bash
npx tsc --noEmit
# Expected: No type errors
```

## Task 2: Setup Supabase Client
**Time:** 3 minutes
**Files:** src/lib/supabase.ts

[Continue pattern...]
```

## Quality Gates

**Before execution:**
- [ ] Every task 2-5 minutes
- [ ] All file paths exact  
- [ ] Code snippets complete
- [ ] Verification commands specified
- [ ] Architecture makes sense

**Plan review via sub-agent:**
```bash
# Dispatch review sub-agent
sessions_spawn agent=generic model=claude-sonnet task="Review implementation plan for completeness and feasibility"
```

## File Organization

Save plans to project directories:
```
project/
  implementation-plans/
    auth-system-plan.md
    payment-flow-plan.md
  src/
  package.json
```

Not in docs/superpowers/plans/ (that's for Superpowers framework)

## Integration Patterns

### With subagent-dev
1. Create plan using this skill
2. Hand off to `subagent-dev` for execution
3. Track progress via plan TODO checkboxes

### DRY, YAGNI, TDD Integration
```markdown
## Task 5: Write Auth Hook Test
**Time:** 4 minutes
**Files:** src/hooks/__tests__/useAuth.test.ts

### Steps  
- [ ] Create test file (TDD - test first)
- [ ] Write happy path test
- [ ] Write error case test
- [ ] Verify test fails (red state)

### Code
```typescript
import { renderHook } from '@testing-library/react';
import { useAuth } from '../useAuth';

describe('useAuth', () => {
  it('should return initial auth state', () => {
    const { result } = renderHook(() => useAuth());
    expect(result.current.user).toBeNull();
    expect(result.current.loading).toBe(true);
  });
});
```

### Verify
```bash
npm test useAuth.test.ts
# Expected: Test fails (red) - hook not implemented yet
```
```

## Example Task

```markdown
### Task 1: Auth Types (2 min)
**Files:** src/types/auth.ts

#### Steps
- [ ] Create User interface with id, email, name fields
- [ ] Create AuthState interface with user, loading, error
- [ ] Export both interfaces

#### Code
```typescript
export interface User {
  id: string;
  email: string;
  name?: string;
}

export interface AuthState {
  user: User | null;
  loading: boolean;
  error: string | null;
}
```

#### Verify
```bash
npx tsc --noEmit
# Expected: No type errors
```
```

## Commit Strategy

Commit after each task: `"feat: add auth types"`, `"feat: add auth provider"`

## Anti-Patterns

**Avoid:**
- Tasks >5 minutes → split further
- Vague file references → use exact paths
- Incomplete code snippets → provide full code
- Missing verification → add specific commands
- Architecture-first thinking → plan structure before tasks
- Scope creep → validate single subsystem only

**Red flags:**
- Task says "similar to..." → provide exact code
- File path has "..." → specify complete path
- Verification says "should work" → give exact expected output
- Plan covers >1 major subsystem → split it

## Handoff to Execution

After plan approval:
1. Save plan file to project directory
2. Use `subagent-dev` skill for execution
3. Track progress via plan TODO checkboxes
4. Update plan if blockers require scope changes

**Plan is a contract:** Implementer follows it exactly. Changes require new plan approval cycle.

## Gotchas
- Plans that reference "see existing code" fail when given to sub-agents with no context — always include the actual code snippets
- Overplanning kills momentum — if the user says "just do it", skip the discuss phase and plan quickly
- 2-5 minute task estimate assumes a competent sub-agent — budget 2x for complex logic or unfamiliar codebases
- File paths must be absolute or relative to project root — sub-agents don't inherit working directory
- Plans for SPA projects (WIM) vs SSR projects (TCC) need different verification commands
- Don't plan tests for prototype/hackathon work — use the rapid-prototyper agent instead

## Gotchas

- **Plans that reference "see existing code" fail when given to sub-agents with no context** — always include the actual code snippets in the plan, not references
- **Overplanning kills momentum** — if the user says "just do it", skip the discuss phase and go straight to execution
- **2-5 minute task estimate assumes a competent sub-agent** — budget 2x for complex logic, unfamiliar frameworks, or integration work
- **File paths must be absolute or relative to project root** — sub-agents don't inherit working directory context from main session