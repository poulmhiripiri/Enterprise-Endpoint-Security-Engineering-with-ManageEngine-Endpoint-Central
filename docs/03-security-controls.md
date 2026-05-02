# Security Controls Implemented

## Control 1: Endpoint Agent Deployment

**Purpose:** Bring endpoints under centralised management.

**Implementation:** Install ManageEngine Endpoint Central agent on Windows and Linux endpoints.

**Risk reduced:** Unmanaged endpoints, limited visibility, inconsistent controls.

**Evidence:** Endpoint appears in the Endpoint Central Cloud console.

---

## Control 2: Asset Inventory

**Purpose:** Maintain visibility of hardware, software, and endpoint health.

**Implementation:** Run inventory scans and review computer details, installed software, disk usage, antivirus details, and endpoint status.

**Risk reduced:** Unknown assets, shadow IT, outdated software, poor lifecycle management.

---

## Control 3: Malware and Ransomware Protection

**Purpose:** Detect malware-like activity and validate security monitoring workflows.

**Implementation:** Enable malware protection dashboards and test using a controlled ransomware simulator in a lab VM.

**Risk reduced:** Ransomware impact, delayed detection, lack of alert validation.

**Important note:** Simulator testing should only be performed in an authorised lab environment.

---

## Control 4: Email Alerting

**Purpose:** Notify administrators of security and operational events.

**Implementation:** Configure email alerts for inventory summary, software removal, disk space depletion, ransomware alerts, and endpoint changes.

**Risk reduced:** Missed events, delayed response, lack of operational visibility.

---

## Control 5: Remote Endpoint Operations

**Purpose:** Support endpoint troubleshooting and response.

**Implementation:** Test remote task manager, remote chat, and remote shutdown capability.

**Risk reduced:** Slow support response, inability to act during endpoint incidents.

---

## Control 6: BitLocker Visibility

**Purpose:** Validate encryption posture.

**Implementation:** Review BitLocker management dashboards and disk encryption status.

**Risk reduced:** Data exposure from lost or stolen devices.

---

## Control 7: Patch Management

**Purpose:** Identify and remediate missing patches.

**Implementation:** Review patch dashboards, identify critical missing patches, investigate patch failures, and monitor deployment summaries.

**Risk reduced:** Exploitation of known vulnerabilities.

---

## Control 8: Device Control / USB Blocking

**Purpose:** Restrict unauthorised removable media.

**Implementation:** Create Device Control policy and validate USB blocking on endpoints.

**Risk reduced:** Data leakage, malware introduction through removable media, uncontrolled peripheral use.

---

## Control 9: Browser Security

**Purpose:** Reduce browser-based security risks.

**Implementation:** Review and configure browser threat prevention, browser DLP, web filtering, and browser restriction settings.

**Risk reduced:** Phishing, malicious downloads, drive-by compromise, risky browser extensions, unsupported browser usage.

---

## Control 10: Reporting and Governance

**Purpose:** Provide evidence for operational management and security governance.

**Implementation:** Generate and review executive threat summaries, patch summaries, inventory reports, antivirus reports, BitLocker reports, device audit reports, and patch deployment reports.

**Risk reduced:** Poor audit readiness, lack of accountability, weak management visibility.
