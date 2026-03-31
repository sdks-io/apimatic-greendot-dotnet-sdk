
# Account Search Result

Represents a summary result for an account returned by a search operation.

## Structure

`AccountSearchResult`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier for the account. |
| `ProductKey` | `int?` | Optional | The key identifying the product associated with the account. |
| `ProgramCode` | `string` | Optional | The program code under which the account was issued. |
| `PartnerKey` | `int?` | Optional | The key identifying the partner associated with the account. |
| `AccountStatusKey` | `int?` | Optional | The key representing the current status of the account. |
| `FirstName` | `string` | Optional | The first name of the primary account holder. |
| `LastName` | `string` | Optional | The last name of the primary account holder. |
| `UserId` | `Guid?` | Optional | The unique identifier for the user associated with the account. |
| `AccountHolderIdentifier` | `Guid?` | Optional | The unique identifier for the account holder. |
| `PartnerAccountId` | `string` | Optional | The partner-specific account identifier, if the account is linked to a partner system. |
| `Bin` | `string` | Optional | The Bank Identification Number (BIN) associated with the account or payment instrument. |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier4",
  "productKey": 134,
  "programCode": "programCode2",
  "partnerKey": 50,
  "accountStatusKey": 212
}
```

