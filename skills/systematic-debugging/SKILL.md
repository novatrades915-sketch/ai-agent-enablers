---
name: systematic-debugging  
description: Four-phase scientific debugging approach - Root Cause Investigation → Pattern Analysis → Hypothesis Testing → Implementation. Iron law - NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST. Includes 3-fix rule, red flags list, and TDD integration.
---

# Systematic Debugging

Scientific debugging method adapted from Superpowers. Never guess - investigate, analyze, hypothesize, then implement with failing test first.

## When to Use

**Use for:** Production bugs, intermittent issues, complex system failures, performance problems
**Don't use for:** Obvious syntax errors, compiler messages, simple typos

## Iron Law

**NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST**

If you're tempted to "try something quick" - STOP. Investigation phase is mandatory.

## Four-Phase Process

### Phase 1: Root Cause Investigation

**Objective:** Understand exactly what's happening and why

#### Diagnostic Instrumentation
Add logging at every component boundary:

```javascript
// React/Vite example
console.log('[AuthProvider] State change:', { user, loading, error });
console.log('[API] Request:', { method, url, data });  
console.log('[Supabase] Response:', { data, error });
```

```python
# Python/FastAPI example  
logger.info(f"[Auth] Login attempt: {email}")
logger.info(f"[DB] Query result: {len(results)} rows")
logger.error(f"[API] Error: {str(e)}")
```

#### Root Cause Tracing
Work backward from symptom to source:

```markdown
## Symptom
User login fails silently, no error message shown

## Trace Backward
1. UI shows no error → Check error state in component
2. Error state is null → Check API call error handling  
3. API call succeeds → Check response parsing
4. Response parsing extracts wrong field → ROOT CAUSE FOUND
```

#### Investigation Checklist
- [ ] Reproduce issue reliably
- [ ] Check logs at each system boundary  
- [ ] Trace data flow backward from failure point
- [ ] Identify the exact moment/location where expected != actual
- [ ] Document the root cause in specific terms

### Phase 2: Pattern Analysis  

**Objective:** Understand the broader context and similar failure modes

#### Questions to Ask
- Is this an isolated incident or part of a pattern?
- What changed recently that might have introduced this?
- Are there similar bugs in related components?
- What assumptions were made that proved incorrect?

#### Stack-Specific Patterns

**React/Vite:** Stale closures, useEffect dependencies, HMR cache
**Next.js:** SSR hydration mismatches, API middleware ordering  
**Supabase:** RLS policies, schema/TypeScript mismatches
**Python:** Import paths, async context handling
**Node.js:** Event loop blocking, memory leaks

### Phase 3: Hypothesis Testing

**Objective:** Form single, testable hypothesis about the fix

#### Scientific Method Rules
- **One hypothesis at a time** - don't change multiple variables
- **Minimal test** - smallest possible change to validate hypothesis  
- **Single variable** - change exactly one thing per test
- **Measurable outcome** - define success/failure criteria upfront

#### Hypothesis Template
```markdown
## Hypothesis
[Specific change] will fix [specific problem] because [reasoning]

## Test  
1. Make minimal change: [exact change]
2. Test condition: [exact test]  
3. Expected outcome: [specific result]
4. Actual outcome: [to be filled]
5. Conclusion: [hypothesis confirmed/rejected]
```

#### Example
```markdown
## Hypothesis
Adding error boundary around AuthProvider will catch the unhandled promise rejection because the async auth state update is throwing outside of React's error handling

## Test
1. Wrap AuthProvider in ErrorBoundary component
2. Trigger login with invalid credentials  
3. Expected: Error boundary catches error, shows fallback UI
4. Actual: Error boundary triggered, error displayed
5. Conclusion: Hypothesis confirmed - unhandled promise was the issue
```

### Phase 4: Implementation

**Objective:** Implement verified fix with failing test first

#### TDD Integration (Required)
```markdown
## Step 1: Write Failing Test
```javascript
test('login with invalid credentials shows error message', async () => {
  render(<AuthProvider><LoginForm /></LoginForm></AuthProvider>);
  
  fireEvent.click(screen.getByRole('button', { name: 'Login' }));
  
  await waitFor(() => {
    expect(screen.getByText(/invalid credentials/i)).toBeInTheDocument();
  });
});
```

## Step 2: Run Test (Should Fail)
```bash
npm test -- --testPathPattern=auth
# Expected: Test fails - no error message shown
```

## Step 3: Implement Fix
[Apply the validated fix from hypothesis testing]

## Step 4: Run Test (Should Pass)  
```bash
npm test -- --testPathPattern=auth
# Expected: Test passes - error message now appears
```
```

## 3-Fix Rule

**If 3 attempted fixes fail, STOP immediately and question the architecture**

This indicates:
- Wrong mental model of the system
- Architectural problem requiring design change
- Missing fundamental understanding

**Escalation protocol:**
1. Document all 3 failed attempts with reasoning
2. Escalate to human with specific architectural questions
3. Do not attempt 4th fix without approval

## Red Flags - Catch Yourself Guessing

**Stop immediately if you find yourself:**
- "Let me try changing this and see what happens"
- "This worked in a similar situation"  
- "Maybe if I just restart the server"
- "I'll add some console.logs and figure it out"
- "The documentation says to do X, so I'll do X"
- "Stack Overflow suggests this approach"

**Instead, go back to Phase 1** - Root Cause Investigation

## Red Flags - Stop and Investigate

- "Let me try this and see what happens"
- "This worked in a similar situation"  
- "Maybe if I just restart the server"
- "The documentation says to do X"

**Instead:** Return to Phase 1 - Root Cause Investigation

## Anti-Patterns

Making multiple changes, skipping reproduction, fixing symptoms not causes, assuming correlation = causation

## Integration with Other Skills

- Triggered by `subagent-dev` when issues found
- Escalates to human after 3-fix rule  
- Pairs with `implementation-planning` for redesign

## Documentation

Track: Symptom → Root Cause → Failed Hypotheses → Successful Fix → Prevention

Remember: **Investigation before implementation, always.**

## Gotchas
- Python SSL can break on some machines — use `curl` or Node.js for HTTP diagnostics, never Python requests/urllib
- Supabase errors: check RLS policies FIRST — it's the #1 cause of "empty results" in both projects
- Browser-dependent bugs: Browser automation can be unreliable — use `curl` for API testing, not browser
- Build failures after dependency updates: check Node v24 compatibility (some older packages warn/fail)
- If the same fix fails twice, it's NOT the same root cause — re-investigate from scratch

## Gotchas

- **Python SSL can break on some machines** — use curl or Node.js for HTTP diagnostics, not Python requests
- **Supabase errors: check RLS policies FIRST** — it's the #1 cause of "empty results" and "permission denied" errors
- **Browser-dependent bugs: Browser automation can be unreliable** — use curl for API testing, not browser network tab
- **Build failures after dependency updates: check Node v24 compatibility** — some older packages haven't updated for Node 24 breaking changes