# OWASP-Informed Web Application Testing Checklist

**Target:** `http://192.168.56.102/dvwa/` (local DVWA on Metasploitable2 only)
**Assessment date:** [Insert date range of testing]
**Tester:** Aneke Victoria Kosisochukwu

Use one status per item: **Not tested / No issue observed / Potential finding / Verified finding**.

| Assessment area | What to review | Status | Evidence / notes |
|---|---|---|---|
| Scope and architecture | Confirm the target is the local lab instance only | Verified finding | Confirmed 192.168.56.102 reachable only via host-only adapter (target_reachable.PNG) |
| Reconnaissance | Identify application pages and observed requests | Verified finding | whatweb.PNG, nmap.PNG, gobuster.PNG |
| Input handling | Observe how the app handles user-supplied input | Verified finding | No sanitisation observed at Low security across all modules tested |
| SQL injection | Complete the designated local training challenge | Verified finding | WEB-01, WEB-02 — sqli_union_extraction.PNG, sqli_blind_true.png |
| Cross-Site Scripting | Complete the designated local training challenge | Verified finding | WEB-05, WEB-06 — xss_reflected.PNG, [XSS Stored screenshot] |
| Authentication | Review login/logout behaviour with dummy data | Not tested | Not in scope for this assessment |
| Access control | Review intended access boundaries in training challenges | Verified finding | WEB-07 CSRF — password change performed without re-authentication |
| Session handling | Observe session behaviour without extracting or sharing tokens | Not tested | Not in scope for this assessment |
| Security configuration | Review response headers and error handling | No issue observed | Reviewed during ZAP scan (zap_scan.PNG); see ZAP alert detail for specifics |
| Error handling | Record whether errors expose unnecessary technical detail | Potential finding | PHP warnings observed during File Inclusion testing exposed internal file paths |
| File handling | Review how the app includes/serves files | Verified finding | WEB-04 LFI — [LFI /etc/passwd screenshot] |
| Command handling | Review how the app passes input to system commands | Verified finding | WEB-03 Command Injection — [Command Execution screenshot] |
| Request forgery | Review whether state-changing actions require a token | Verified finding | WEB-07 CSRF — [CSRF PoC + Password Changed screenshots] |
| Reporting and remediation | Link each verified issue to evidence and remediation | Verified finding | See vulnerability-report-template.md Section 8 |

## Rules for recording a finding

1. Give each finding a unique ID, such as `WEB-01`.
2. State the exact local page or feature tested.
3. Describe the steps and harmless input used.
4. Record the observed result, not what you expected to happen.
5. Attach the screenshot filename.
6. Explain impact and severity rationale.
7. Recommend a fix and a safe retest.
8. If evidence is incomplete, label it **Potential** rather than **Verified**.