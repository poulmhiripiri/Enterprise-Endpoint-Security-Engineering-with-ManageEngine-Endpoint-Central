# Device Control Policy: USB Restriction

## Purpose

To reduce the risk of data leakage and malware introduction through removable media by restricting unauthorised USB devices.

## Scope

Applies to managed endpoints enrolled in ManageEngine Endpoint Central.

## Policy Statement

Only authorised removable storage devices should be permitted. All unauthorised USB storage devices should be blocked or restricted according to business requirements.

## Implementation Steps

1. Log in to ManageEngine Endpoint Central.
2. Navigate to **Device Control**.
3. Open **Policies**.
4. Select **Create Policy**.
5. Define USB/removable media restrictions.
6. Assign the policy to the target endpoint group.
7. Deploy the policy.
8. Validate enforcement by inserting a USB device on a test endpoint.
9. Review device audit reports for timestamped evidence.

## Validation Evidence

- Policy applied successfully
- USB restriction tested
- Device audit report reviewed

## Business Risk Reduced

- Data exfiltration through removable media
- Malware introduction through USB devices
- Unauthorised copying of sensitive files
