
# Fee Detail Model

Represents the details of a fee applied to a Green Dot Funds Transfer (GFT) operation.
Contains the type and amount of the fee, providing a breakdown of costs associated with the transfer.
Used in transfer-related responses to give transparency about individual fees charged as part of the transaction.

## Structure

`FeeDetailModel`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FeeType` | `string` | Optional | The type of fee (e.g., "service", "processing", "network"). |
| `FeeAmount` | `double?` | Optional | The monetary amount of the fee. |

## Example (as JSON)

```json
{
  "feeType": "feeType2",
  "feeAmount": 96.84
}
```

