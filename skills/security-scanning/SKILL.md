---
name: security-scanning
description: Comprehensive security auditing, vulnerability scanning, and threat modeling for web applications. Use when performing security audits, dependency scanning, OWASP compliance checks, threat modeling, or security hardening. Use for React/Vite, Next.js, Python, and Supabase projects. Don't use when asking general coding questions unrelated to security.
---

# Security Scanning

Perform comprehensive security assessments on web applications and APIs.

## Tools Used

- `exec` — run scanning tools (npm audit, pip-audit, semgrep, etc.)
- `Read` / `Edit` — inspect and fix source code
- `web_fetch` — check OWASP resources, CVE databases
- `browser` — test live endpoints for security headers, HTTPS, etc.

## Quick Scan Procedure

For a fast security check on any project:

1. **Dependency scan**
   ```bash
   # Node.js projects
   cd /path/to/project && npm audit --json 2>/dev/null | head -100
   
   # Python projects
   pip-audit 2>/dev/null || pip install pip-audit && pip-audit
   ```

2. **Secret detection** — grep for exposed credentials
   ```bash
   grep -rn "password\|secret\|api_key\|token" --include="*.ts" --include="*.tsx" --include="*.py" --include="*.env" . | grep -v node_modules | grep -v ".git"
   ```

3. **Security headers check** — verify HTTP headers on live site
   ```bash
   curl -sI https://yoursite.com | grep -iE "strict-transport|content-security|x-frame|x-content-type"
   ```

   ```bash
   # Check that all tables have RLS enabled
   # Query Supabase dashboard or use supabase CLI
   supabase db lint 2>/dev/null
   ```

## Full Security Audit

### Phase 1: Reconnaissance

1. Identify the tech stack (package.json, requirements.txt, framework)
2. Map all API endpoints and routes
3. Identify authentication mechanisms
4. List external integrations and data flows

### Phase 2: Vulnerability Scanning

Run these checks in order:

**Dependencies:**
```bash
# npm
npm audit --audit-level=moderate
# Check for critical CVEs
npm audit --json | python3 -c "import sys,json; d=json.load(sys.stdin); print(f'Critical: {d.get(\"metadata\",{}).get(\"vulnerabilities\",{}).get(\"critical\",0)}')"

# Python
pip-audit --format=json --output=audit.json
safety check 2>/dev/null
```

**Static Analysis with Semgrep:**
```bash
# Install if needed
pip install semgrep 2>/dev/null

# Run OWASP rules
semgrep --config=p/owasp-top-ten .
semgrep --config=p/javascript .  # For React/Next.js
semgrep --config=p/python .       # For Python
```

**Hardcoded Secrets:**
```bash
# Use trufflehog or gitleaks
gitleaks detect --source=. --no-git 2>/dev/null || \
  grep -rn "sk_live\|AKIA\|ghp_\|eyJ" --include="*.ts" --include="*.py" .
```

### Phase 3: OWASP Top 10 Checklist

**REQUIREMENT:** Map every finding to its corresponding OWASP category. Include at least 2 different OWASP categories in the final report.

- [ ] **A01 Broken Access Control** — Check RLS policies, route guards, API auth, missing authentication, privilege escalation
- [ ] **A02 Cryptographic Failures** — HTTPS enforced, no hardcoded secrets, proper hashing, weak encryption, exposed tokens
- [ ] **A03 Injection** — Parameterized queries, input sanitization, no raw SQL, XSS prevention, command injection
- [ ] **A04 Insecure Design** — Rate limiting, proper error handling, no info leakage, insufficient validation
- [ ] **A05 Security Misconfiguration** — Security headers, CORS policy, default creds removed, unnecessary services
- [ ] **A06 Vulnerable Components** — npm audit / pip-audit clean, outdated libraries, known CVEs
- [ ] **A07 Auth Failures** — MFA support, session management, password policies, brute force protection
- [ ] **A08 Data Integrity** — CSP headers, SRI for CDN resources, signed deploys, tamper detection
- [ ] **A09 Logging Failures** — Security events logged, no sensitive data in logs, monitoring gaps
- [ ] **A10 SSRF** — Validate URLs, restrict internal network access, URL redirection abuse

### Phase 4: Threat Modeling (STRIDE)

For each component, evaluate:

| Threat | Question |
|--------|----------|
| **S**poofing | Can identity be faked? |
| **T**ampering | Can data be modified in transit/storage? |
| **R**epudiation | Can actions be denied without proof? |
| **I**nformation Disclosure | Can sensitive data leak? |
| **D**enial of Service | Can the service be overwhelmed? |
| **E**levation of Privilege | Can users access unauthorized resources? |

### Phase 5: Report

Generate a markdown report:
```markdown
# Security Audit Report — [Project Name]
**Date:** YYYY-MM-DD
**Auditor:** OpenClaw Security Scan

## Summary
- Critical: X | High: X | Medium: X | Low: X

## Findings
### [SEVERITY] Finding Title
- **Location:** exact file path and line number
- **OWASP Category:** A0X - Category Name
- **CVE/Reference:** CVE-YYYY-XXXX or OWASP reference
- **Impact:** Specific exploitation scenario 
- **Fix:** Code example or exact configuration change
- **Verification:** Command or test to verify fix

## Recommendations
1. Immediate actions (critical/high)
2. Short-term improvements
3. Long-term security posture
```

## Project-Specific Notes

- Check Supabase RLS policies on all tables
- Verify anon key vs service role key usage (anon key is public, never use service key client-side)
- Check CORS on Supabase functions
- Verify CSP headers in Vite config

- Check `next.config.js` security headers
- Verify API route authentication
- Check for SSR data leakage in `getServerSideProps`
- Verify environment variables aren't exposed to client (NEXT_PUBLIC_ prefix)

### Python Scripts
- Check for `subprocess` calls with user input (command injection)
- Verify no `eval()` or `exec()` with untrusted data
- Check file operations for path traversal
- Verify API keys loaded from environment, not hardcoded

## Automated Security Scan Script

Save and run this for quick checks:
```bash
#!/bin/bash
echo "=== Security Quick Scan ==="
echo "--- Dependency Vulnerabilities ---"
[ -f package.json ] && npm audit --audit-level=moderate 2>/dev/null
[ -f requirements.txt ] && pip-audit 2>/dev/null

echo "--- Hardcoded Secrets ---"
grep -rn "password.*=\|secret.*=\|api_key.*=" --include="*.ts" --include="*.py" --include="*.env" . 2>/dev/null | grep -v node_modules | head -20

echo "--- Security Headers ---"
if [ -n "$1" ]; then
  curl -sI "$1" | grep -iE "strict-transport|content-security|x-frame|x-content-type"
fi
echo "=== Done ==="
```
