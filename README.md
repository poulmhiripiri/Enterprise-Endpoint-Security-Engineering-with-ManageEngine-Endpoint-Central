# Enterprise Endpoint Security Policy Engineering with ManageEngine Endpoint Central

**A recruiter-friendly, hands-on endpoint security project demonstrating how enterprises and SMEs enforce multilayer endpoint protection using ManageEngine Endpoint Central.**

This project documents the design, configuration, testing, validation, and reporting of endpoint security controls across Windows and Linux endpoints. It demonstrates practical experience in unified endpoint management, malware protection, vulnerability and patch management, device control, browser security, BitLocker visibility, remote endpoint operations, alerting, executive reporting, and evidence-based security governance.

---

## Why this project matters

Modern organisations do not secure endpoints using one control alone. They reduce risk by combining multiple layers: asset visibility, agent enrolment, anti-malware monitoring, ransomware simulation testing, patch remediation, USB/device restrictions, browser hardening, encryption visibility, remote response actions, and reporting.

This repository shows how those layers were implemented and validated in a lab environment using **ManageEngine Endpoint Central Cloud**, with screenshots and evidence captured throughout the configuration lifecycle.

---

## Recruiter / Hiring Manager Summary

This project demonstrates hands-on capability in:

- Endpoint Central agent deployment and endpoint enrolment
- Windows and Linux endpoint onboarding
- Asset inventory and endpoint visibility
- Malware protection and ransomware simulation testing
- Email alerting and operational notifications
- Remote endpoint management and response actions
- BitLocker encryption visibility
- Patch management and failed patch troubleshooting
- USB/device control enforcement
- Browser threat prevention, web filtering, and browser restriction policies
- Executive reporting for security posture, patching, inventory, and endpoint auditability
- Translating technical configuration into governance, risk, and compliance evidence

**Positioning:** Infrastructure / Endpoint Security / Cybersecurity Engineer with strong enterprise operations experience across banking, ISP, and SME-style environments.

---

## Project Architecture

```mermaid
flowchart LR
    Admin[Endpoint / Security Administrator] --> Portal[ManageEngine Endpoint Central Cloud]
    Portal --> AgentWin[Windows Endpoint Agent]
    Portal --> AgentLinux[Linux Endpoint Agent]
    Portal --> Inventory[Asset Inventory]
    Portal --> Malware[Malware & Ransomware Protection]
    Portal --> Patch[Patch Management]
    Portal --> Device[Device Control / USB Restriction]
    Portal --> Browser[Browser Security]
    Portal --> Reports[Executive & Technical Reports]
    Portal --> Alerts[Email Alerts]

    Malware --> Alerts
    Patch --> Reports
    Device --> Reports
    Browser --> Reports
    Inventory --> Reports
```

See: [`diagrams/endpoint-security-architecture.mmd`](diagrams/endpoint-security-architecture.mmd)

---

## Repository Structure

```text
.
├── README.md
├── docs/
│   ├── 01-project-overview.md
│   ├── 02-implementation-walkthrough.md
│   ├── 03-security-controls.md
│   ├── 04-reporting-and-governance.md
│   └── 05-recruiter-review-notes.md
├── diagrams/
│   ├── endpoint-security-architecture.mmd
│   └── multilayer-security-control-flow.mmd
├── policies/
│   ├── device-control-usb-restriction-policy.md
│   ├── browser-security-policy.md
│   └── patch-management-policy.md
├── reports/
│   └── executive-summary-template.md
├── screenshots/
│   └── extracted screenshots from the implementation evidence
└── evidence/
    └── ManageEngine_EndPoint_Central_by_Poul.pdf
```

---

## Implemented Security Layers

| Security Layer | What was demonstrated | Business value |
|---|---|---|
| Endpoint enrolment | Windows and Linux agent onboarding | Centralised visibility and control |
| Asset inventory | Endpoint discovery, hardware/software visibility | Better audit, lifecycle, and risk decisions |
| Malware protection | Ransomware simulator testing and dashboard validation | Validates detection and response readiness |
| Alerting | Email notifications for inventory, software removal, disk space, ransomware alerts | Improves operational response time |
| Remote endpoint operations | Remote chat, task manager, shutdown actions | Enables support and containment workflows |
| BitLocker visibility | Encryption state validation | Supports data protection and compliance |
| Patch management | Missing critical patches and failed patch troubleshooting | Reduces exposure to known vulnerabilities |
| Device control | USB restriction policy and validation | Reduces data leakage and removable-media risk |
| Browser security | Browser threat prevention, DLP, web filtering, and restriction | Reduces web-based attack surface |
| Reporting | Executive threat, patch, inventory, antivirus, BitLocker, and device audit reports | Turns technical controls into governance evidence |

---

## Key Screenshots

Representative screenshots are available in the [`screenshots/`](screenshots/) folder:

- Project introduction and scope
- Endpoint Central agent reporting
- Linux agent enrolment
- Alert configuration and email notification previews
- Ransomware simulator dashboard
- BitLocker management and encryption evidence
- Critical missing patch dashboard
- USB device control policy and validation
- Browser restriction policy
- Executive threat and patch reports

---

## Skills Demonstrated

**Endpoint & Infrastructure Security:** ManageEngine Endpoint Central, Windows endpoint management, Linux endpoint onboarding, endpoint inventory, BitLocker visibility, patch operations, device control, browser security, alerting and reporting.

**Cybersecurity Operations:** vulnerability reduction, ransomware simulation validation, anti-malware monitoring, risk-based remediation, operational alerting, exception handling, audit reporting.

**Governance & Documentation:** security policy writing, executive reporting, evidence-based controls, risk acceptance for legacy systems, repeatable implementation documentation.

---

## Suggested LinkedIn / CV Project Description

**Enterprise Endpoint Security Policy Engineering – ManageEngine Endpoint Central**  
Designed and documented a multilayer endpoint security implementation using ManageEngine Endpoint Central, covering Windows and Linux agent onboarding, asset inventory, malware and ransomware simulation testing, patch management, USB/device restrictions, browser hardening, BitLocker visibility, email alerting, remote endpoint operations, and executive reporting. Produced recruiter-ready documentation showing how endpoint controls support operational resilience, risk reduction, and security governance across enterprise and SME environments.

---

## Disclaimer

This project was completed in a controlled virtual lab environment for professional development and portfolio demonstration. Any screenshots, hostnames, or email details should be reviewed and redacted before publishing publicly if they reveal sensitive information.
