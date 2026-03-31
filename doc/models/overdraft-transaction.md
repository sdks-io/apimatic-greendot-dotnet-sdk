
# Overdraft Transaction

Represents a single overdraft transaction record.

## Structure

`OverdraftTransaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EstablishmentCategory` | `string` | Optional | The merchant category for the establishment where the transaction occurred. |
| `EstablishmentName` | `string` | Optional | The name of the establishment where the transaction occurred. |
| `TransactionDate` | `DateTime?` | Optional | The date and time when the overdraft transaction occurred. |
| `TransactionAmount` | `double?` | Optional | The amount of the overdraft transaction. |
| `OverdraftFee` | `double?` | Optional | The overdraft fee charged for this transaction. |
| `GracePeriodDate` | `DateTime?` | Optional | The grace period date for the overdraft transaction. |
| `NextOdpPeriod` | `DateTime?` | Optional | The start date of the next overdraft protection period. |
| `IsNegativeOver45Days` | `bool?` | Optional | Indicates whether the account has been negative for over 45 days. |
| `MerchantCategoryCode` | `string` | Optional | The merchant category code for the transaction, if available. |
| `FeatureKey` | `int?` | Optional | The feature key associated with the overdraft transaction. |
| `IsReversal` | `bool?` | Optional | Indicates whether this transaction is a reversal of a previous overdraft transaction. |
| `TransactionIdentifier` | `string` | Optional | Unique identifier for the overdraft transaction. |

## Example (as JSON)

```json
{
  "establishmentCategory": "establishmentCategory4",
  "establishmentName": "establishmentName2",
  "transactionDate": "2016-03-13T12:52:32.123Z",
  "transactionAmount": 70.32,
  "overdraftFee": 95.4
}
```

