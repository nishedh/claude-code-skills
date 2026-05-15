---
name: security-review
description: "OWASP Top 10 2021 security review for a code repository. Generates a structured JSON report, creates Jira tickets for every finding, and supports --verify mode to check fixes and auto-close resolved tickets."
trigger: /security-review
---

# /security-review

Run an OWASP Top 10 2021 security review against a code repository, save a structured JSON report to disk, and create Jira tasks for each finding. Supports a verify mode to re-check issues after a developer fixes them.

## Usage

```
/security-review                                          # review the current working directory (default)
/security-review <repo-name>                              # review a named repo under the repos base path
/security-review <repo-name> <model>                      # specify Claude model (default: claude-sonnet-4-6)
/security-review <repo-name> --verify                     # re-check all open issues in latest report
/security-review <repo-name> --verify --issue SCRUM-42    # verify one specific Jira issue
/security-review --verify                                 # verify all open issues for the current directory
```

**No arguments = current directory.** If the user types `/security-review` with no repo name, use the current working directory as the repo path and its folder name as the repo name.

## Configuration (edit to match your environment)

| Setting | Value |
|---|---|
| Repos base path | `C:\Users\KavitaWadhwa\workspace_claude\` |
| Reports storage | `C:\Users\KavitaWadhwa\.claude\security-reports\` |
| Jira project key | `SCRUM` |
| Jira cloud ID | `e6865c1e-b6d9-427d-908e-b12ea2a226d7` |
| Default model | `claude-sonnet-4-6` |

---

## Procedure A — Full Security Review (default, no --verify)

### Step 1 — Parse arguments and locate the repository

Extract from the user's command:
- `repo-name` (optional, first positional arg if it doesn't start with `--`)
- `model` (optional, second positional arg if it doesn't start with `--`)
- `--verify` flag
- `--issue <jira-key>` option

**Repo path resolution (in order):**
1. If `repo-name` was given → resolve `<repos-base-path>\<repo-name>`
2. If no `repo-name` was given → use the **current working directory** as the repo path; use its folder name as the repo name for reports and Jira titles

If the resolved folder doesn't exist, tell the user and stop.

### Step 2 — Enumerate source files

Use Glob to list all source files, excluding:
- `.git/**`, `node_modules/**`, `venv/**`, `.venv/**`, `__pycache__/**`
- Binaries: `*.pyc`, `*.exe`, `*.dll`, `*.so`, `*.whl`, `*.zip`, `*.tar.gz`

Print: `Reviewing N source files in <repo-name>...`

### Step 3 — Read source files

Use the Read tool on every source file. For repos with more than 50 files, prioritize in this order:
1. Entry points, `main.*`, `app.*`, `server.*`
2. Authentication and authorization modules
3. Database / data-access layers
4. HTTP handlers and API route definitions
5. Configuration, secrets, environment handling
6. Third-party API integrations

### Step 4 — Apply the OWASP Top 10 2021 Checklist

Check every file and cross-file pattern for all of the following. Record file path and line number for each finding.

#### A01:2021 — Broken Access Control
- Sensitive operations (create, update, delete, read PII) accessible without authentication checks
- Direct object references not validated against the caller's identity or role
- Missing function-level access control (any caller can invoke privileged functions)
- CORS configured to allow arbitrary origins on sensitive endpoints
- Force browsing to admin or internal endpoints

#### A02:2021 — Cryptographic Failures
- Hardcoded credentials, API keys, tokens, or passwords in source code or default parameters
- Sensitive data transmitted without encryption (HTTP, not HTTPS)
- Weak or deprecated algorithms: MD5, SHA1, DES, RC4
- Insufficient randomness for tokens, session IDs, transaction IDs (predictable format)
- Missing SSL/TLS certificate validation (`verify=False`, `InsecureRequestWarning`)
- Secrets stored without rotation, expiry, or masking in logs

#### A03:2021 — Injection
- SQL injection: string concatenation or f-strings in queries instead of parameterized queries
- Command injection: unsanitized user input passed to `subprocess`, `os.system`, `eval`, `exec`
- Template injection: user input rendered in Jinja2, Mako, or similar without escaping
- LDAP, XPath, NoSQL injection patterns
- Log injection: unsanitized user input written directly to log messages

#### A04:2021 — Insecure Design
- Race conditions: check-then-act patterns without atomicity (read stock, check, then decrement — no lock)
- Missing transactional rollback: partial multi-step operations (reserve A, fail on B, A never released)
- Missing business logic guards: empty collections accepted, negative quantities, zero-value transactions
- Off-by-one boundary errors that affect security or business correctness
- Missing rate limiting on sensitive or expensive operations
- No idempotency protection on payment or state-change operations

#### A05:2021 — Security Misconfiguration
- Debug mode, verbose error messages, or stack traces enabled in non-development paths
- Default or example credentials present (`tok_valid`, `password123`, `admin/admin`)
- Unnecessary services, endpoints, or features enabled
- Error handling exposing internal paths, library names, or version strings to callers

#### A06:2021 — Vulnerable and Outdated Components
- Dependencies pinned to known-vulnerable versions (check `requirements.txt`, `package.json`, `Gemfile`)
- No dependency pinning at all (wildcard or unpinned versions)
- Use of deprecated or unmaintained libraries

#### A07:2021 — Identification and Authentication Failures
- No account lockout or brute-force protection on login or sensitive operations
- Weak or absent session expiry
- Credentials or tokens exposed in URLs, query parameters, or logs
- No multi-factor authentication on high-privilege operations
- Predictable or guessable authentication tokens

#### A08:2021 — Software and Data Integrity Failures
- Deserialization of untrusted data without type or schema validation (`pickle`, `yaml.load`, `eval`)
- No integrity check on downloaded artifacts or external data
- CI/CD pipelines that can be subverted by untrusted input

#### A09:2021 — Security Logging and Monitoring Failures
- Sensitive values (API tokens, PII, passwords, card numbers) written to logs in plaintext
- Missing audit log entries for security-relevant events: authentication, access denied, data mutations
- Log injection: user-controlled strings passed directly to loggers
- No alerting on repeated failures or anomalous patterns

#### A10:2021 — Server-Side Request Forgery (SSRF)
- User-controlled URLs passed to HTTP clients (`requests.get(user_url)`) without allowlist validation
- Internal network resources fetched based on user-provided hostnames or IP addresses

### Step 5 — Generate the JSON report

Produce a JSON report matching this exact schema. Assign sequential local IDs (SEC-001, SEC-002, ...).

```json
{
  "repo": "<repo-name>",
  "timestamp": "<ISO-8601 UTC timestamp>",
  "model": "<model-used>",
  "summary": {
    "critical": 0,
    "high": 0,
    "medium": 0,
    "low": 0
  },
  "issues": [
    {
      "id": "SEC-001",
      "jira_key": null,
      "title": "Short descriptive title of the finding",
      "severity": "CRITICAL|HIGH|MEDIUM|LOW",
      "owasp_category": "A04:2021 - Insecure Design",
      "cwe": "CWE-362",
      "file": "relative/path/from/repo/root/file.py",
      "line": 27,
      "evidence": "verbatim problematic code line(s)",
      "description": "Clear explanation of why this is a vulnerability and what an attacker could do",
      "recommendation": "Specific fix with corrected code example",
      "status": "OPEN"
    }
  ]
}
```

**Severity criteria:**
- **CRITICAL**: Exploitable remotely with no authentication; direct data breach or system compromise
- **HIGH**: Exploitable with low effort; significant data exposure, corruption, or financial impact
- **MEDIUM**: Requires specific conditions to exploit; moderate impact
- **LOW**: Defense-in-depth issue; best practice violation; unlikely to be exploited alone

Save the report to two locations:
1. `<reports-storage>\<repo-name>\latest.json` (always overwrite)
2. `<reports-storage>\<repo-name>\<YYYYMMDD-HHMMSS>.json` (timestamped archive)

Create the directory with PowerShell if it doesn't exist:
```powershell
New-Item -ItemType Directory -Force "C:\Users\KavitaWadhwa\.claude\security-reports\<repo-name>"
```

### Step 6 — Create Jira issues

For each finding, create a Jira Task using `mcp__claude_ai_Atlassian_Rovo__createJiraIssue` with:
- **cloudId**: `e6865c1e-b6d9-427d-908e-b12ea2a226d7`
- **projectKey**: `SCRUM`
- **issueType**: `Task`
- **summary**: `[SECURITY][<SEVERITY>] <title> — <repo-name>`
- **description**: structured Markdown (see template below)

**Jira description template:**
```
## Security Finding: <title>

**Severity**: <severity>
**OWASP Category**: <owasp_category>
**CWE**: <cwe>
**Repository**: <repo-name>
**File**: `<file>` line <line>

## Evidence
```
<evidence>
```

## Description
<description>

## Recommendation
<recommendation>

---
*Generated by /security-review on <timestamp>. Local report ID: <id>*
```

After creating each issue, record the returned Jira key in `issues[n].jira_key` in the JSON report and re-save both `latest.json` and the archive.

### Step 7 — Print summary table

```
╔══════════════════════════════════════════════════════════════════════╗
║  Security Review: <repo-name>
║  Model: <model>  |  Date: <date>
╠══════╦══════════╦══════════════╦═══════════════════════════╦══════════╣
║  ID  ║ Severity ║ OWASP        ║ File:Line                 ║ Jira     ║
╠══════╬══════════╬══════════════╬═══════════════════════════╬══════════╣
║ ...  ║ ...      ║ ...          ║ ...                       ║ ...      ║
╚══════╩══════════╩══════════════╩═══════════════════════════╩══════════╝
Total: N issues — C critical  H high  M medium  L low
Jira tickets created in project SCRUM (nishedhnawal4.atlassian.net).
Report saved: C:\Users\KavitaWadhwa\.claude\security-reports\<repo-name>\latest.json
```

---

## Procedure B — Verify Mode (--verify)

### Step 1 — Load the baseline report

Read `C:\Users\KavitaWadhwa\.claude\security-reports\<repo-name>\latest.json`.
If the file doesn't exist, stop and tell the user to run a full review first.

If `--issue <jira-key>` was given, filter to only the issue with that `jira_key`. Otherwise process all issues with `status: "OPEN"` or `status: "PARTIALLY_FIXED"`.

### Step 2 — Re-read and re-check each issue

For each issue to verify:
1. Read the file at `issue.file` (resolve relative to repo root)
2. Examine the code around `issue.line` (±25 lines of context)
3. Determine whether the vulnerability described in `issue.description` is still present
4. Consider whether the root cause has been addressed or just the symptom

### Step 3 — Assign new status

| Finding | Status |
|---|---|
| Vulnerability no longer present; root cause addressed | `FIXED` |
| Still present, unchanged | `OPEN` |
| Partially mitigated but not fully resolved | `PARTIALLY_FIXED` |

### Step 4 — Transition Jira tickets for FIXED issues

For each issue marked `FIXED`:
1. Use `mcp__claude_ai_Atlassian_Rovo__getTransitionsForJiraIssue` to get valid transitions
2. Transition to "Done" using `mcp__claude_ai_Atlassian_Rovo__transitionJiraIssue`
3. Add a comment using `mcp__claude_ai_Atlassian_Rovo__addCommentToJiraIssue`:
   `Security issue verified as fixed by /security-review --verify on <date>. Evidence: <brief explanation of what changed>.`

### Step 5 — Update and save the report

Update `status` on each re-checked issue. Re-save `latest.json` and write a new timestamped archive.

### Step 6 — Print verification summary

```
╔══════════════════════════════════════════════════════════════════════╗
║  Verification: <repo-name>  |  Date: <date>
╠══════════╦══════════╦══════════════════╦══════════════════════════════╣
║ Jira     ║ Severity ║ Status           ║ Title                        ║
╠══════════╬══════════╬══════════════════╬══════════════════════════════╣
║ SCRUM-5  ║ HIGH     ║ ✅ FIXED         ║ Race condition in inventory  ║
║ SCRUM-6  ║ MEDIUM   ║ ❌ STILL OPEN    ║ Missing input validation      ║
╚══════════╩══════════╩══════════════════╩══════════════════════════════╝
Fixed: N  |  Still open: M  |  Partially fixed: P
```

---

## Notes for the reviewing model

- Do not report false positives. If a pattern looks suspicious but is provably safe in context, skip it.
- Do not duplicate issues. If BUG 1 and BUG 6 in a file describe the same root cause (e.g., missing lock), create one issue that covers both, not two.
- Always quote the exact problematic line(s) in the `evidence` field — never paraphrase.
- Recommendations must be actionable. Prefer showing corrected code over abstract advice.
- In verify mode, be conservative: only mark FIXED if the root cause is genuinely addressed, not just the specific line changed.
