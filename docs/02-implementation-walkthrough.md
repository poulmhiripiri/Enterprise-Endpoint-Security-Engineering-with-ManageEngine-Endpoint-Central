# Implementation Walkthrough

## 1. Endpoint Central Portal Access and Agent Download

The implementation began by accessing the ManageEngine Endpoint Central Cloud portal and downloading the endpoint agent package.

Evidence:

- Cloud portal access
- Agent download workflow
- Agent installation wizard on Windows endpoint
- Endpoint reporting successfully into the Endpoint Central console

Screenshots:

- `screenshots/03-agent-reporting-portal.png`

## 2. Windows Endpoint Enrolment

A Windows endpoint was enrolled by running the ManageEngine agent installer. The agent installation was validated by checking the endpoint status in the Endpoint Central Cloud console.

Validation points:

- Agent installation completed successfully
- Endpoint appeared in the managed computers list
- Inventory and management actions became available

## 3. Linux Endpoint Enrolment

A Kali Linux endpoint was enrolled using the Linux agent installation process. This demonstrated cross-platform endpoint management capability and showed that the platform can provide visibility beyond Windows-only environments.

Validation points:

- Linux installation command executed
- Endpoint checked in to the cloud console
- Linux device appeared in the managed computers dashboard

Screenshots:

- `screenshots/04-linux-agent-enrolment.png`

## 4. Inventory Scan

Inventory scans were used to collect endpoint details including system information, hardware information, software information, and endpoint health indicators.

Security value:

- Identifies unmanaged or under-managed assets
- Supports software audit and lifecycle management
- Helps security teams identify outdated software and unauthorised applications

## 5. Alert Configuration

Email alerting was configured for operational visibility. Alerts were tested for inventory summary, software removal, disk space depletion, and ransomware-related events.

Security value:

- Improves response time
- Reduces dependency on manual dashboard checks
- Supports operational monitoring and accountability

Screenshots:

- `screenshots/05-alert-configuration.png`
- `screenshots/06-email-notifications.png`

## 6. Malware and Ransomware Simulation Testing

A ransomware simulator was executed in a controlled Windows 11 VM to validate anti-ransomware visibility and alerting behaviour.

Validation points:

- Dashboard visibility before testing
- Ransomware simulator execution in controlled environment
- Alert generated in the Endpoint Central dashboard
- Email alert generated
- Simulation files reviewed and false positives handled appropriately
- Antivirus protection re-enabled after testing

Screenshots:

- `screenshots/07-ransomware-simulator-dashboard.png`

## 7. Remote Endpoint Operations

Remote endpoint management functions were tested, including task manager visibility, remote chat, and remote shutdown.

Security and operations value:

- Allows IT teams to support users remotely
- Supports emergency endpoint containment workflows
- Provides endpoint-level operational control during incidents

## 8. BitLocker Management

BitLocker visibility was reviewed to confirm encryption posture.

Security value:

- Confirms whether endpoint disks are encrypted
- Supports data protection and compliance requirements
- Helps identify endpoints requiring remediation

Screenshots:

- `screenshots/08-bitlocker-management.png`

## 9. Patch Management

Patch dashboards were reviewed to identify missing patches, including critical patches. Failed patch details were investigated through the console and vendor knowledge base guidance.

Security value:

- Reduces known vulnerability exposure
- Supports vulnerability remediation SLAs
- Provides patch status evidence for management reporting

Screenshots:

- `screenshots/09-critical-missing-patches.png`

## 10. Device Control / USB Restriction

A USB restriction policy was created and applied through Device Control.

Validation points:

- Policy created under Device Control
- Policy applied successfully
- USB blocking tested on endpoint
- Device audit reporting reviewed

Screenshots:

- `screenshots/10-device-control-policy.png`
- `screenshots/11-usb-blocking-validation.png`

## 11. Browser Security

Browser security controls were reviewed and configured, including browser threat prevention, browser data leakage prevention, web filtering, and browser restriction.

Security value:

- Reduces browser-based attack surface
- Limits risky browser usage
- Helps control data leakage through web activity
- Supports standardisation on approved browsers

Screenshots:

- `screenshots/12-browser-restriction-policy.png`

## 12. Reporting and Governance

Endpoint Central reports were reviewed across user logins, threats, patches, inventory, antivirus, malware protection, BitLocker, device audit, and patch deployment.

Security value:

- Converts technical controls into business evidence
- Supports audit readiness
- Helps leadership understand endpoint risk posture
- Enables continuous improvement
