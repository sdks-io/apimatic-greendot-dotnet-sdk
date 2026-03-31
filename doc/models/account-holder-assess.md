
# Account Holder Assess

Represents an account holder's assessment information for Mobile Remote Deposit Capture (MRDC) eligibility.
Contains identifiers and KYC (Know Your Customer) gate status used to determine if the account holder meets all prerequisites for MRDC transactions.

## Structure

`AccountHolderAssess`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier of the account associated with the account holder being assessed for MRDC eligibility. |
| `UserIdentifier` | `string` | Optional | The unique identifier of the user (account holder) being assessed for MRDC eligibility. |
| `PendingkycGate` | `string` | Optional | The current pending KYC (Know Your Customer) gate or status for the account holder.<br>Indicates if there are any outstanding KYC requirements that must be satisfied before MRDC transactions can proceed. |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier6",
  "userIdentifier": "userIdentifier2",
  "pendingkycGate": "pendingkycGate6"
}
```

