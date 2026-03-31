
# Create Idv

Represents the response object for an IDV (Identity Verification) operation.
Contains the KYC (Know Your Customer) state data, including OFAC screening status, overall KYC status, and any pending KYC gates.
Used to communicate the current verification and compliance state for a user after an IDV request.

## Structure

`CreateIdv`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `KycStateData` | [`KycStateData`](../../doc/models/kyc-state-data.md) | Optional | Represents the Know Your Customer (KYC) state data for a user.<br>Contains information about OFAC (Office of Foreign Assets Control) screening status, overall KYC status, and any pending KYC gates.<br>Used to track regulatory compliance and the current state of user verification during onboarding or account management. |

## Example (as JSON)

```json
{
  "kycStateData": {
    "ofacStatus": "ofacStatus6",
    "kycStatus": "kycStatus2",
    "kycPendingGate": "kycPendingGate0"
  }
}
```

