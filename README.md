# Project 3 — Web Application Security Assessment and OWASP Vulnerability Testing

**Official project title:** Security Assessment and Penetration Testing of a Vulnerable Web Application Using the OWASP Testing Methodology.

This repository provides a guided, evidence-focused workflow for completing Project 3 in the supplied Cybersecurity Capstone Project brief.

## Lab scope and safety

- Test **only** the DVWA (Damn Vulnerable Web Application) instance running on the Metasploitable2 virtual machine that you run locally in your own Kali Linux virtual machine, reachable at `http://192.168.56.102/dvwa/`.
- Keep testing confined to the host-only network adapter connecting Kali and Metasploitable2, unless your instructor has explicitly approved another isolated lab network.
- Do not scan public websites, school/company systems, or other people's devices.
- Use dummy accounts and fictional data only. Do not enter real passwords or personal information.
- Do not use the workflow to access, alter, or extract other users' data.
- Shut down or save the state of both virtual machines when you finish.

## Recommended beginner setup

- Virtual machines: Kali Linux and Metasploitable2 in VirtualBox, connected via a host-only network adapter.
- Lab application: DVWA (Damn Vulnerable Web Application), running on Metasploitable2's built-in Apache/PHP/MySQL stack.
- Interception/testing tools: Burp Suite Community Edition and/or OWASP ZAP.
- Browser: Firefox inside Kali.

The workflow is built around DVWA on Metasploitable2 throughout.

## Repository structure

```text
Project-3-Web-Application-Security-Assessment/
├── README.md
├── workflow/
│   ├── workflow.md
│   ├── testing-checklist.md
│   └── architecture.md
├── commands/
│   └── commands.sh
├── report/
│   ├── vulnerability-report-template.md
│   └── findings-register.csv
├── evidence/
└── resources/
    └── scope-and-safety.md
```

## How to begin

1. Open VirtualBox and start both the Kali Linux and Metasploitable2 virtual machines.
2. Open this project folder in VS Code or a text editor.
3. Read `workflow/workflow.md` from Step 1 and complete one step at a time.
4. Save every requested screenshot in `evidence/`, using the exact filename specified.
5. Record only findings you personally verify. Mark anything not tested as **Not tested**.
6. Complete the report template and findings register before submission.

## Main deliverables from the capstone brief

- Web application architecture diagram.
- OWASP vulnerability assessment checklist.
- Screenshots of identified vulnerabilities.
- Proof-of-concept demonstrations in the local lab.
- Risk assessment and remediation report.
- Final web application security assessment.

## Important

The commands in `commands/commands.sh` are a reference, not a blind automation script. Read each command and run it individually at the matching workflow step. Some commands require `sudo`; the workflow labels these clearly.