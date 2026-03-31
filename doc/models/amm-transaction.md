
# Amm Transaction

## Structure

`AmmTransaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmmTransactionKey` | `long?` | Optional | - |
| `TransactionAmount` | `double?` | Optional | - |
| `TransactionDate` | `DateTime?` | Optional | - |
| `TransferIdentifier` | `Guid?` | Optional | - |
| `TransactionStatus` | `string` | Optional | - |
| `CreateDate` | `DateTime?` | Optional | - |

## Example (as JSON)

```json
{
  "ammTransactionKey": 160,
  "transactionAmount": 134.7,
  "transactionDate": "2016-03-13T12:52:32.123Z",
  "transferIdentifier": "00000cf6-0000-0000-0000-000000000000",
  "transactionStatus": "transactionStatus0"
}
```

