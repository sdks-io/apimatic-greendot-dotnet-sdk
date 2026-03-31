
# Assess Transfer Fee

Represents a transfer fee assessment, including the fee type, frequency, and amount.
Used to communicate or calculate the fees associated with a transfer operation, such as transaction, service, or recurring fees.
Supports business logic for fee calculation, display, and compliance in transfer-related workflows.

## Structure

`AssessTransferFee`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional | The type of fee being assessed (e.g., "Transaction", "Service", "Recurring"). |
| `Frequency` | `string` | Optional | The frequency at which the fee is applied (e.g., "OneTime", "Monthly", "PerTransfer"). |
| `Amount` | `double?` | Optional | The amount of the fee to be assessed, in the relevant currency. |

## Example (as JSON)

```json
{
  "type": "type4",
  "frequency": "frequency0",
  "amount": 62.16
}
```

