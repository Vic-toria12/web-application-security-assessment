# Project 3 Workflow — Web Application Security Assessment

**Environment:** Kali Linux in VirtualBox
**Target:** Metasploitable2 virtual machine running DVWA at `http://192.168.56.102/dvwa/`
**Testing approach:** OWASP-informed, manual and controlled testing
**Evidence folder:** `evidence/`

> Only test the local lab target created in this workflow. Do not substitute a public website or an organisation's live application.

## Phase 1 — Environment preparation

### Step 1. Confirm Kali is running
- **What to do:** Start your Kali Linux virtual machine and log in.
- **Command:** No command required.
- **Expected result:** Kali desktop loads successfully.
- **Verification:** Open Terminal and run `whoami` and `ip a`.
- **Screenshot:** `evidence/01-kali-desktop-and-terminal.png` — show the Kali desktop and terminal with the logged-in username and network interfaces visible. Do not expose personal network details.
- **Notes:** Confirm Kali's host-only adapter has an IP in the same subnet as the target (192.168.56.x).

### Step 2. Confirm target reachability
- **What to do:** Start the Metasploitable2 virtual machine and verify it is reachable from Kali over the host-only network.
- **Command (normal user):** `ping -c 4 192.168.56.102`
- **Expected result:** Replies received with no packet loss.
- **Verification:** `curl -I http://192.168.56.102/dvwa/` returns an HTTP response.
- **Screenshot:** `evidence/target_reachable.PNG` — show the successful ping/curl output.
- **Notes:** If unreachable, confirm both VMs use the same host-only adapter in VirtualBox network settings.

### Step 3. Install and verify assessment tools
- **What to do:** Confirm Burp Suite Community Edition and OWASP ZAP are installed on Kali, or install them if missing.
- **Command (sudo, if needed):** `sudo apt install burpsuite zaproxy`
- **Expected result:** Both tools launch successfully.
- **Verification:** `burpsuite --version` (if supported) or check the About screen; same for ZAP.
- **Screenshot:** `evidence/zap_installed.PNG` — show ZAP's installed/launched state.
- **Notes:** Do not install random scripts; use Kali's own repositories.

## Phase 2 — Reconnaissance

### Step 4. Fingerprint the target application
- **What to do:** Identify the web technologies in use.
- **Command (normal user):** `whatweb http://192.168.56.102/dvwa/`
- **Expected result:** Technology stack (Apache, PHP, etc.) is identified.
- **Verification:** Compare output against known DVWA/Metasploitable2 defaults.
- **Screenshot:** `evidence/whatweb.PNG` — show the whatweb output.
- **Notes:** Record the exact banner/version strings returned for your report.

### Step 5. Review HTTP headers and run service scans
- **What to do:** Check response headers and run an Nmap service/version scan.
- **Command (normal user):** `curl -I http://192.168.56.102/dvwa/` and `nmap -sV -sC 192.168.56.102`
- **Expected result:** Open ports, running services, and header details are identified.
- **Verification:** Cross-check Nmap's reported services against what whatweb found.
- **Screenshot:** `evidence/nmap.PNG`, `evidence/http_header.PNG`
- **Notes:** Record any outdated software versions flagged by Nmap.

### Step 6. Enumerate directories and files
- **What to do:** Run directory brute-forcing and check for commonly exposed files.
- **Command (normal user):** `gobuster dir -u http://192.168.56.102/dvwa/ -w /usr/share/wordlists/dirb/common.txt`
- **Expected result:** A list of accessible directories/files on the target.
- **Verification:** Manually visit a few discovered paths to confirm they load.
- **Screenshot:** `evidence/gobuster.PNG`
- **Notes:** Also manually check `robots.txt`, `config/`, and `docs/` for exposed information.

## Phase 3 — Proxy interception and mapping

### Step 7. Configure Burp Suite as an intercepting proxy
- **What to do:** Launch Burp Suite and set its proxy listener to `127.0.0.1:8080`. Configure Firefox to use this as a manual proxy.
- **Command:** No command required (GUI configuration).
- **Expected result:** Firefox traffic routes through Burp and appears in its HTTP history.
- **Verification:** Browse to `http://192.168.56.102/dvwa/` and confirm the request appears in Burp's Proxy > HTTP history.
- **Screenshot:** `evidence/burp_installed.PNG`, `evidence/burp_request_login.PNG`
- **Notes:** Restrict Burp's scope to `http://192.168.56.102/dvwa` to avoid capturing unrelated traffic.

### Step 8. Capture login and map application modules
- **What to do:** Log into DVWA through the proxied browser and review each vulnerability module link in Burp's site map.
- **Command:** No command required.
- **Expected result:** The login POST request and each module's requests are visible in Burp's HTTP history and site map.
- **Verification:** Confirm `burp_site_map.PNG` shows the full DVWA module structure.
- **Screenshot:** `evidence/burp_login_request.PNG` (or `burp_request_login.PNG`), `evidence/burp_site_map.PNG`, `evidence/burp_scope.PNG`
- **Notes:** Note session cookie handling for later CSRF/session discussion.

## Phase 4 — Automated scanning

### Step 9. Configure and run an OWASP ZAP scan
- **What to do:** Launch ZAP, set its proxy listener to `127.0.0.1:8081` (or default), configure the context scope to `http://192.168.56.102/dvwa.*`, excluding the logout page, then run Spider followed by Active Scan.
- **Command:** No command required (GUI configuration).
- **Expected result:** ZAP crawls the application and reports a list of alerts by severity.
- **Verification:** Confirm the alert count and severity breakdown (your run returned 30 alerts: 2 High, 9 Medium, 10 Low, 9 Info).
- **Screenshot:** `evidence/zap_context.PNG`, `evidence/zap_spider_result.PNG`, `evidence/zap_scan.PNG`, `evidence/zap_site_tree.PNG`, `evidence/zap_started.PNG`
- **Notes:** Review each High/Medium alert manually to confirm it isn't a false positive before including it in findings.

## Phase 5 — Controlled manual vulnerability testing

### Step 10. SQL Injection
- **What to do:** Test the SQL Injection module with a classic authentication-bypass-style payload.
- **Command:** No terminal command required; use the local browser and proxy.
- **Payload:** `' OR '1'='1` in the User ID field.
- **Expected result:** The application returns data for all records instead of one, confirming the query logic was altered.
- **Verification:** Repeat the test and confirm the result is reproducible.
- **Screenshot:** `evidence/sqli_union_extraction.PNG`
- **Notes:** Do not apply payloads to any system outside this deliberately vulnerable local lab target.

### Step 11. SQL Injection (Blind)
- **What to do:** Test the Blind SQL Injection module using a time-based payload.
- **Payload:** `1' AND SLEEP(5)-- -` in the User ID field.
- **Expected result:** The response is delayed by approximately the injected sleep duration, confirming the condition executed server-side.
- **Verification:** Repeat with a false condition (e.g. `SLEEP(0)`) and confirm no delay occurs, isolating the behaviour to the injected condition.
- **Screenshot:** `evidence/sqli_blind_true.png`, `evidence/sqli_blind_false.PNG`
- **Notes:** Record response times for both true and false conditions in your report.

### Step 12. OS Command Injection
- **What to do:** Test the Command Execution module by appending a command to the expected ping input.
- **Payload:** `127.0.0.1; whoami` (or `127.0.0.1 && id`) in the ping field.
- **Expected result:** The output of the injected command appears alongside the normal ping output.
- **Verification:** Try a second command (e.g. `id`) and confirm it also executes.
- **Screenshot:** [add your Command Execution screenshot filename]
- **Notes:** Do not run destructive commands; read-only commands (`whoami`, `id`, `pwd`) are sufficient to prove the vulnerability.

### Step 13. Local File Inclusion
- **What to do:** Test the File Inclusion module by requesting a sensitive local file via the `page` parameter.
- **Payload:** `http://192.168.56.102/dvwa/vulnerabilities/fi/?page=/etc/passwd`
- **Expected result:** The contents of `/etc/passwd` are disclosed in the page output.
- **Verification:** Confirm the result is reproducible and note any PHP warnings displayed alongside it.
- **Screenshot:** [add your LFI /etc/passwd screenshot filename]
- **Notes:** Do not attempt to read files outside the scope of proving disclosure (e.g. do not attempt to pull credentials or private keys).

### Step 14. Cross-Site Scripting (Stored)
- **What to do:** Submit a script payload into the guestbook Message field on the XSS Stored module.
- **Payload:** `<script>alert(1)</script>`
- **Expected result:** The script executes immediately, and again on every subsequent page load, confirming persistence.
- **Verification:** Reload the page and confirm the alert fires again without resubmitting the form.
- **Screenshot:** [add your XSS Stored screenshot filename]
- **Notes:** Use only harmless `alert()` proof-of-concept payloads; do not use scripts that exfiltrate real cookies or data.

### Step 15. Cross-Site Scripting (Reflected)
- **What to do:** Submit a script payload into the `name` parameter on the XSS Reflected module.
- **Payload:** `<script>alert('XSS')</script>`
- **Expected result:** The script executes immediately in the response page.
- **Verification:** Confirm the payload is reflected directly in the page's HTML without encoding.
- **Screenshot:** `evidence/xss_reflected.PNG`
- **Notes:** Do not use scripts to steal cookies, capture credentials, or affect other users. A visible, harmless demonstration is sufficient.

### Step 16. Cross-Site Request Forgery
- **What to do:** Confirm the password-change function can be triggered without a token, then demonstrate this with a self-submitting proof-of-concept page.
- **Command:** No terminal command required for the manual test; create the PoC file with `nano csrf_poc.html`.
- **Expected result:** The admin password changes automatically when the PoC page loads, with no direct interaction with the DVWA site itself.
- **Verification:** Confirm you were not required to click anything on the DVWA site; log in with the new password to confirm the change took effect, then reset the password back to default.
- **Screenshot:** [add your CSRF PoC + "Password Changed" screenshot filenames]
- **Notes:** Do not attempt password guessing against real accounts or bypass access controls on live systems — this test only demonstrates the missing anti-CSRF token on your own local lab account.

## Phase 6 — Risk assessment and remediation

### Step 17. Security headers review
- **What to do:** Review observable response headers, error handling, and application configuration exposed by the local lab.
- **Command (normal user):** `curl -I http://192.168.56.102/dvwa/`
- **Expected result:** You obtain response headers that can be reviewed.
- **Verification:** Record only headers actually present or absent; do not assume a missing header is automatically exploitable.
- **Screenshot:** `evidence/http_header.PNG`
- **Notes:** Explain the possible impact and context of each observation (e.g. missing `Content-Security-Policy`).

### Step 18. Record verified findings
- **What to do:** Enter each verified issue into `report/findings-register.csv` and the report template.
- **Command:** No command required.
- **Expected result:** Each finding has a unique ID, evidence reference, impact, severity rationale, and remediation.
- **Verification:** Every finding maps to an evidence screenshot or reproducible observation.
- **Screenshot:** No separate screenshot required — these are referenced in the report itself.
- **Notes:** If no issue was verified in an area, say so. Never fabricate results.

### Step 19. Assign risk ratings
- **What to do:** Rate verified findings using a consistent method (qualitative High/Medium/Low/Critical, or CVSS if your course requires it).
- **Command:** No command required.
- **Expected result:** Each finding has a reasoned severity and business/technical impact.
- **Verification:** Confirm the severity matches the demonstrated impact, not just a tool's default label.
- **Notes:** Do not claim a CVSS score unless you have calculated and documented its vector.

### Step 20. Recommend remediation
- **What to do:** Provide a practical fix for every verified finding, such as parameterized database queries, context-aware output encoding, secure session handling, least privilege, or secure response-header configuration where relevant.
- **Command:** No command required.
- **Expected result:** Each recommendation directly addresses the root cause.
- **Verification:** Check that every finding has at least one actionable recommendation and a retest method.
- **Notes:** Distinguish general best practice from a fix confirmed by retesting.

## Phase 7 — Reporting and close-down

### Step 21. Complete the final report
- **What to do:** Complete `report/vulnerability-report-template.md`.
- **Command:** No command required.
- **Expected result:** The report includes scope, methodology, architecture, tools, results, risk ratings, evidence references, and remediation.
- **Verification:** Check that all claims match your own screenshots and observations.
- **Notes:** Include your name, course details, and date only where required by your school.

### Step 22. Verify evidence files
- **What to do:** Review the evidence folder and compare it with the screenshot list in this workflow.
- **Command (normal user, from project root):** `ls -lh evidence/`
- **Expected result:** Evidence files are present and use the required filenames.
- **Verification:** Open the images and confirm they are readable and show the stated evidence.
- **Notes:** Do not submit blank, duplicate, unreadable, or unrelated screenshots.

### Step 23. Stop the lab environment
- **What to do:** Shut down or save the state of the Metasploitable2 and Kali virtual machines after testing.
- **Command:** Use VirtualBox's Machine menu to send an ACPI shutdown signal, or save the machine state.
- **Expected result:** Both virtual machines stop cleanly.
- **Verification:** Confirm the VMs show as "Powered Off" or "Saved" in the VirtualBox Manager.
- **Notes:** Keep the virtual machines if you need them for a later session; you do not need to delete the virtual disks.

## Troubleshooting

- **Target unreachable:** Revisit Step 2 and confirm both VMs are on the same host-only network adapter.
- **Burp/ZAP not intercepting:** Confirm Firefox's manual proxy settings match the listener address and port configured in the tool.
- **Password change didn't apply (CSRF test):** Confirm you were still logged into DVWA in the same browser session when opening the proof-of-concept file.
- **LFI payload fails:** Try an absolute path (`/etc/passwd`) instead of a relative traversal path, as directory depth can vary.