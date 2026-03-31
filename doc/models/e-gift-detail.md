
# E Gift Detail

Represents the details of an eGift transaction, including identifiers, amount, classification, description, and participant information.

## Structure

`EGiftDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransactionIdentifier` | `string` | Optional | The unique identifier for the eGift transaction. |
| `TransactionAmount` | `double?` | Optional | The amount of the eGift transaction. |
| `TransClass` | `string` | Optional | The classification or type of the transaction (e.g., "gift", "reward"). |
| `Description` | `string` | Optional | A description of the eGift transaction. |
| `SourceInformation` | [`Consumer`](../../doc/models/consumer.md) | Optional | Represents consumer information used as the source or target in a transfer operation.<br>Contains account, purse, and personal details, as well as merchant and funding source information.<br>Used to provide context about the sender or recipient in transfer-related APIs, including display and reporting. |
| `TargetInformation` | [`Consumer`](../../doc/models/consumer.md) | Optional | Represents consumer information used as the source or target in a transfer operation.<br>Contains account, purse, and personal details, as well as merchant and funding source information.<br>Used to provide context about the sender or recipient in transfer-related APIs, including display and reporting. |

## Example (as JSON)

```json
{
  "transactionIdentifier": "transactionIdentifier4",
  "transactionAmount": 150.78,
  "transClass": "transClass6",
  "description": "description0",
  "sourceInformation": {
    "accountIdentifier": "accountIdentifier0",
    "purseIdentifier": "purseIdentifier8",
    "purseNumber": "purseNumber4",
    "firstName": "firstName6",
    "lastName": "lastName2"
  }
}
```

