
# Business Event

Represents a business event, including event identifiers, type, status, timestamps, related transactions, encrypted data, fraud data, and associated account information.
Used to encapsulate all relevant data for a business event in the system, supporting event tracking, auditing, and secure data transfer.

## Structure

`BusinessEvent`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EventIdentifier` | `Guid?` | Optional | Gets or sets the unique identifier for the business event. |
| `EventType` | `string` | Optional | Gets or sets the type of the business event (e.g., "TransactionPosted", "AccountUpdated"). |
| `EventStatus` | `string` | Optional | Gets or sets the status of the business event (e.g., "Pending", "Completed").<br>Optional; may be null. |
| `EventDateTime` | `DateTime?` | Optional | Gets or sets the date and time when the event occurred, in UTC. |
| `DeliveredDateTime` | `DateTime?` | Optional | Gets or sets the date and time when the event was delivered, in UTC.<br>Optional; may be default if not delivered. |
| `Transactions` | [`List<Transaction>`](../../doc/models/transaction.md) | Optional | Gets or sets the list of transactions associated with the event.<br>Optional; may be null if no transactions are present. |
| `EncryptedTransactions` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `FraudData` | [`List<StringObjectKeyValuePair>`](../../doc/models/string-object-key-value-pair.md) | Optional | Gets or sets the fraud data associated with the event as a list of key-value pairs.<br>Optional; may be null if no fraud data is present. |
| `Account` | [`Account`](../../doc/models/account.md) | Optional | Represents a Green Dot account, including identifiers, product and status information, account holders, purses, eligibility, and related metadata.<br>This class is used to provide a comprehensive view of an account's state, configuration, and associated entities for account management, transfer, and reporting operations. |

## Example (as JSON)

```json
{
  "eventIdentifier": "000004d8-0000-0000-0000-000000000000",
  "eventType": "eventType2",
  "eventStatus": "eventStatus6",
  "eventDateTime": "2016-03-13T12:52:32.123Z",
  "deliveredDateTime": "2016-03-13T12:52:32.123Z"
}
```

