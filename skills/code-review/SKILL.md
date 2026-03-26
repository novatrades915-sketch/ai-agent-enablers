---
name: code-review
description: Comprehensive multi-dimensional code review covering architecture, security, performance, testing, and best practices. Use when reviewing PRs, auditing codebases, or assessing code quality. Covers React/Next.js, Python, TypeScript, and Supabase patterns. Don't use for writing new features from scratch — use fullstack-orchestration instead.
---

# Code Review

Systematic code review across architecture, security, performance, and quality dimensions.

## Tools Used

- `Read` — inspect source files
- `exec` — run linters, type checkers, test suites
- `web_fetch` — check documentation for best practices

## Quick Review Procedure

For reviewing a specific file or set of changes:

1. **Read the code** — understand intent and scope
2. **Run automated checks:**
   ```bash
   # TypeScript/React
   cd /path/to/project
   npx tsc --noEmit 2>&1 | head -30          # Type errors
   npx eslint src/ --format=compact 2>&1 | head -30  # Lint issues
   
   # Python
   ruff check . 2>&1 | head -30              # Lint
   mypy . 2>&1 | head -30                     # Types
   ```
3. **Review against checklist** (below)
4. **Ensure multi-dimensional coverage** — every review MUST address at least 2 different areas from: security, performance, testing, architecture, code quality, maintainability
5. **Write findings** with severity and actionable fixes

## Full Review Checklist

### Architecture & Design
- [ ] Single Responsibility — each function/component does one thing
- [ ] Proper abstraction level — not over-engineered, not under-abstracted
- [ ] Consistent patterns with rest of codebase
- [ ] No circular dependencies
- [ ] Proper error boundaries (React) / error handling (Python)
- [ ] State management appropriate (local vs global vs server state)

### Security
- [ ] No hardcoded secrets or API keys
- [ ] Input validation on all user inputs
- [ ] SQL injection prevention (parameterized queries / ORM)
- [ ] XSS prevention (no `dangerouslySetInnerHTML`, proper escaping)
- [ ] Authentication checks on protected routes/endpoints
- [ ] CORS properly configured
- [ ] No sensitive data in logs or error messages

### Performance
- [ ] No N+1 queries (check ORM calls in loops)
- [ ] Proper React memoization (`useMemo`, `useCallback` where needed)
- [ ] No unnecessary re-renders (check dependency arrays)
- [ ] Large lists use virtualization or pagination
- [ ] Images optimized (Next.js Image, proper formats)
- [ ] No blocking operations in hot paths
- [ ] Database queries use proper indexes

### Testing
- [ ] Critical paths have test coverage
- [ ] Edge cases tested (empty state, error state, boundary values)
- [ ] Mocks are minimal and realistic
- [ ] Tests are readable and maintainable
- [ ] No flaky tests (no timing dependencies)

### Code Quality
- [ ] Clear naming (variables, functions, components)
- [ ] No dead code or commented-out code
- [ ] DRY — no unnecessary duplication
- [ ] Proper TypeScript types (no `any` abuse)
- [ ] Consistent code style
- [ ] Meaningful comments for complex logic (not obvious code)
- [ ] Error messages are user-friendly

### React/Next.js Specific
- [ ] Components are properly typed with TypeScript
- [ ] `useEffect` dependencies are correct and complete
- [ ] No state updates on unmounted components
- [ ] Loading and error states handled
- [ ] Accessibility basics (alt text, aria labels, keyboard nav)
- [ ] Server/client component boundary correct (Next.js App Router)
- [ ] `key` props on list items are stable and unique

### Python Specific
- [ ] Type hints on function signatures
- [ ] Context managers for resources (`with` statements)
- [ ] No bare `except:` — catch specific exceptions
- [ ] f-strings preferred over `.format()` or `%`
- [ ] Virtual environment / dependency management proper
- [ ] No mutable default arguments

### Supabase Specific
- [ ] RLS policies cover all CRUD operations
- [ ] Anon key only used client-side (never service role key)
- [ ] Realtime subscriptions cleaned up on unmount
- [ ] Database functions use `security definer` carefully
- [ ] Edge functions have proper error handling

## Review Output Format

**REQUIREMENT:** Every review must identify at least 3 specific issues with exact code references (file:line) or detailed code descriptions.

```markdown
# Code Review: [File/Feature Name]

## Summary
Overall assessment: ✅ Good / ⚠️ Needs Changes / ❌ Major Issues

## Findings

### 🔴 Critical
1. **[Issue]** — `file.ts:42`
   - Problem: [description]
   - Fix: [specific code change]

### 🟡 Important  
1. **[Issue]** — `file.ts:87`
   - Problem: [description]
   - Suggestion: [improvement]

### 🟢 Suggestions
1. **[Improvement]** — `file.ts:15`
   - Consider: [suggestion]

## Positive Notes
- [Things done well — always include these]
```

## Running a Full Codebase Audit

For a complete codebase review:

```bash
# 1. Get codebase stats
find src/ -name "*.ts" -o -name "*.tsx" | wc -l  # File count
cloc src/ 2>/dev/null || wc -l src/**/*.{ts,tsx} 2>/dev/null  # Lines

# 2. Find complex files (review these first)
find src/ -name "*.ts" -o -name "*.tsx" | xargs wc -l | sort -rn | head -20

# 3. Find potential issues
grep -rn "any" --include="*.ts" --include="*.tsx" src/ | grep -v node_modules | wc -l  # TypeScript any usage
grep -rn "eslint-disable" --include="*.ts" --include="*.tsx" src/ | head -10  # Suppressed rules
grep -rn "TODO\|FIXME\|HACK\|XXX" --include="*.ts" --include="*.tsx" src/ | head -20  # Technical debt markers

# 4. Run full lint + type check
npx tsc --noEmit 2>&1
npx eslint src/ --format=json 2>&1 | python3 -c "import sys,json; d=json.load(sys.stdin); print(f'Errors: {sum(r[\"errorCount\"] for r in d)}, Warnings: {sum(r[\"warningCount\"] for r in d)}')"
```
