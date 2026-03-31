
# Create Kyc 1

Represents the KYC1 gate details returned after a KYC1 request.
Contains the pending KYC gate, its status, and any required properties for further verification.
Used to communicate the next required verification step and current KYC progress for the user.

## Structure

`CreateKyc1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PendingKycGate` | `string` | Optional | The pending KYC gate value indicating the next verification step required for the user. |
| `KycGateStatus` | `string` | Optional | The status of the current KYC gate (e.g., "Pending", "Passed", "Failed"). |
| `RequiredProperties` | `List<string>` | Optional | The list of required properties for the KYC1 gate, such as additional fields or documents needed. |

## Example (as JSON)

```json
{
  "pendingKycGate": "pendingKycGate0",
  "kycGateStatus": "kycGateStatus2",
  "requiredProperties": [
    "requiredProperties2"
  ]
}
```

