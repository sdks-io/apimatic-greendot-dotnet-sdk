
# Fees

Fees – Represents a fee applied to a disbursement transaction.
Used to provide details about individual fees, including the fee amount and the type of fee, in transaction-related responses.

## Structure

`Fees`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FeeAmount` | `double?` | Optional | The amount of the fee applied to the transaction. |
| `FeeType` | `string` | Optional | The type or category of the fee (e.g., "service", "processing", "network"). |

## Example (as JSON)

```json
{
  "feeAmount": 93.84,
  "feeType": "feeType2"
}
```

