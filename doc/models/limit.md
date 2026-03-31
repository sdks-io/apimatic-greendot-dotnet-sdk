
# Limit

Represents a financial or transactional limit applied to an account, user, or operation.
Contains information about the type, frequency, minimum and maximum allowed amounts, remaining amount, and other limit-related metadata.
Used to enforce business rules, compliance, and risk controls for transfers, withdrawals, or other financial activities.

## Structure

`Limit`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional | The type of limit (e.g., "Transfer", "Withdrawal", "Deposit"). |
| `Frequency` | `string` | Optional | The frequency at which the limit applies (e.g., "Daily", "Monthly", "PerTransaction"). |
| `MinimumAmount` | `double?` | Optional | The minimum amount allowed for the operation, in the relevant currency. |
| `MaximumAmount` | `double?` | Optional | The maximum amount allowed for the operation, in the relevant currency. |
| `AmountRemaining` | `double?` | Optional | The remaining amount available under this limit for the current period or context. |
| `InitialTransferDateTime` | `DateTime?` | Optional | The date and time when the initial transfer or operation was performed, if applicable. |
| `SubsequentTransferAllowed` | `bool?` | Optional | Indicates whether subsequent transfers or operations are allowed after the initial one. |
| `Count` | `long?` | Optional | The number of times the operation has been performed or the count of transactions within the limit period. |

## Example (as JSON)

```json
{
  "type": "type4",
  "frequency": "frequency2",
  "minimumAmount": 105.28,
  "maximumAmount": 244.46,
  "amountRemaining": 132.36
}
```

