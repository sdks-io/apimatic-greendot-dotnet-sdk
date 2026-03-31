
# Od Fee Eligible Transaction

Represents a transaction that is eligible for Overdraft (OD) fee assessment.
Contains transaction identifier, transaction date, grace period end, and fee amount.

## Structure

`OdFeeEligibleTransaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransactionIdentifier` | `string` | Optional | Gets or sets the unique identifier for the transaction. |
| `TransactionDate` | `DateTime?` | Optional | Gets or sets the date and time when the transaction occurred.<br>Represents the start of the grace period in PST. |
| `GracePeriodEnd` | `DateTime?` | Optional | Gets or sets the date and time when the grace period ends for this transaction. |
| `FeeAmount` | `double?` | Optional | Gets or sets the fee amount associated with this transaction. |

## Example (as JSON)

```json
{
  "transactionIdentifier": "transactionIdentifier4",
  "transactionDate": "2016-03-13T12:52:32.123Z",
  "gracePeriodEnd": "2016-03-13T12:52:32.123Z",
  "feeAmount": 125.84
}
```

