
# Consumer

Represents consumer information used as the source or target in a transfer operation.
Contains account, purse, and personal details, as well as merchant and funding source information.
Used to provide context about the sender or recipient in transfer-related APIs, including display and reporting.

## Structure

`Consumer`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier of the account associated with the consumer. |
| `PurseIdentifier` | `string` | Optional | The unique identifier of the purse (sub-account or balance container) associated with the consumer. |
| `PurseNumber` | `string` | Optional | The purse number, used for display or reference purposes. |
| `FirstName` | `string` | Optional | The first name of the consumer. |
| `LastName` | `string` | Optional | The last name of the consumer. |
| `NickName` | `string` | Optional | An optional nickname for the consumer, used for display or reference. |
| `Handle` | `string` | Optional | The handle or alias of the consumer, if applicable (e.g., username or unique handle). |
| `MerchantName` | `string` | Optional | The name of the merchant, if the consumer is a merchant or the transfer involves a merchant. |
| `StoreNumber` | `string` | Optional | The store number associated with the merchant, if applicable. |
| `City` | `string` | Optional | The city associated with the consumer, merchant, or transfer. |
| `State` | `string` | Optional | The state or province associated with the consumer, merchant, or transfer. |
| `Last4Pan` | `string` | Optional | The last four digits of the card number (PAN) associated with the consumer, if applicable. |
| `Association` | `string` | Optional | The association or relationship of the consumer to the transfer (e.g., "primary", "secondary", "joint"). |
| `FundingSource` | `string` | Optional | The funding source type or description (e.g., "bank", "card", "cash"). |
| `AccountNumber` | `string` | Optional | The account number associated with the consumer, if applicable. |
| `BankName` | `string` | Optional | The name of the bank associated with the consumer, if applicable. |
| `Status` | `string` | Optional | The current status of the consumer or associated account (e.g., "active", "inactive", "closed"). |
| `Last4AccountNumber` | `string` | Optional | The last four digits of the account number, if applicable. |
| `PurseName` | `string` | Optional | The name of the purse associated with the consumer, if applicable. |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier8",
  "purseIdentifier": "purseIdentifier6",
  "purseNumber": "purseNumber2",
  "firstName": "firstName8",
  "lastName": "lastName0"
}
```

