
# Kyc State Data

Represents the Know Your Customer (KYC) state data for a user.
Contains information about OFAC (Office of Foreign Assets Control) screening status, overall KYC status, and any pending KYC gates.
Used to track regulatory compliance and the current state of user verification during onboarding or account management.

## Structure

`KycStateData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OfacStatus` | `string` | Optional | The OFAC (Office of Foreign Assets Control) screening status for the user.<br>Typical values: "Passed", "Failed", "Pending", or other business-specific status indicators. |
| `KycStatus` | `string` | Optional | The overall KYC (Know Your Customer) status for the user.<br>Typical values: "Verified", "Pending", "Failed", or other business-specific status indicators. |
| `KycPendingGate` | `string` | Optional | The name or code of any pending KYC gate or step that must be completed for full verification.<br>Example: "DocumentVerification", "AddressCheck", or null if no gates are pending. |

## Example (as JSON)

```json
{
  "ofacStatus": "ofacStatus2",
  "kycStatus": "kycStatus6",
  "kycPendingGate": "kycPendingGate4"
}
```

