
# Account Info

Represents information about a single linked account.

## Structure

`AccountInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProspectIdentifier` | `string` | Optional | The unique identifier for the prospect, if the linked account is in a prospect state. |
| `Account` | [`Account`](../../doc/models/account.md) | Optional | Represents a Green Dot account, including identifiers, product and status information, account holders, purses, eligibility, and related metadata.<br>This class is used to provide a comprehensive view of an account's state, configuration, and associated entities for account management, transfer, and reporting operations. |
| `AccountLinkType` | [`AccountLinkType?`](../../doc/models/account-link-type.md) | Optional | The type of link relationship between the primary account and the linked account (e.g., Savings, SecureCreditCard, Custodian, JointAccount). |

## Example (as JSON)

```json
{
  "prospectIdentifier": "prospectIdentifier4",
  "account": {
    "accountIdentifier": "accountIdentifier2",
    "accountReferenceNumber": "accountReferenceNumber2",
    "productCode": "productCode2",
    "productTierKey": 122,
    "cipLevel": "cipLevel8"
  },
  "accountLinkType": "Custodian"
}
```

