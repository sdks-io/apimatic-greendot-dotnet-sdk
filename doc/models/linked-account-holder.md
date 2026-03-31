
# Linked Account Holder

Represents a linked account holder, including personal identifiers and KYC (Know Your Customer) state data.

## Structure

`LinkedAccountHolder`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FirstName` | `string` | Optional | The first name of the account holder. |
| `LastName` | `string` | Optional | The last name of the account holder. |
| `UserIdentifier` | `string` | Optional | The unique user identifier for the account holder. |
| `KycStateData` | [`KycStateData`](../../doc/models/kyc-state-data.md) | Optional | Represents the Know Your Customer (KYC) state data for a user.<br>Contains information about OFAC (Office of Foreign Assets Control) screening status, overall KYC status, and any pending KYC gates.<br>Used to track regulatory compliance and the current state of user verification during onboarding or account management. |

## Example (as JSON)

```json
{
  "firstName": "firstName4",
  "lastName": "lastName4",
  "userIdentifier": "userIdentifier6",
  "kycStateData": {
    "ofacStatus": "ofacStatus6",
    "kycStatus": "kycStatus2",
    "kycPendingGate": "kycPendingGate0"
  }
}
```

