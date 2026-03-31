
# Kyc Gate

Represents a Know Your Customer (KYC) gate, containing the current KYC state data for a user or account.

## Structure

`KycGate`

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

