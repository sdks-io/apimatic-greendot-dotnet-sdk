
# Account Link

Represents a link relationship between two accounts, such as savings, secure credit card, custodian, or joint account.
Used to define how accounts are associated for management, access control, or reporting purposes.

## Structure

`AccountLink`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PrimaryAccountIdentifier` | `string` | Optional | The unique identifier (UID or GUID) of the primary account in the link relationship. |
| `LinkAccountIdentifier` | `string` | Optional | The unique identifier (UID or GUID) of the linked account associated with the primary account. |
| `AccountLinkType` | [`AccountLinkType1?`](../../doc/models/account-link-type-1.md) | Optional | Specifies the type of link relationship between accounts.<br>See Gd.Bos.DataTransfer.AccountLink.AccountLinkType for possible values such as Savings, SecureCreditCard, Custodian, or JointAccount. |
| `StartDate` | `DateTime?` | Optional | The start date of the account link relationship, typically in ISO 8601 format.<br>Indicates when the link became active. |
| `EndDate` | `DateTime?` | Optional | The end date of the account link relationship, typically in ISO 8601 format.<br>Indicates when the link was terminated or expired. |

## Example (as JSON)

```json
{
  "primaryAccountIdentifier": "primaryAccountIdentifier2",
  "linkAccountIdentifier": "linkAccountIdentifier6",
  "accountLinkType": "Savings",
  "startDate": "2016-03-13T12:52:32.123Z",
  "endDate": "2016-03-13T12:52:32.123Z"
}
```

