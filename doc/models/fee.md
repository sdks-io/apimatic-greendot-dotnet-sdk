
# Fee

Represents a fee applied to a transaction or account operation.
Contains details such as the fee identifier, type, description, amount, currency, frequency, and localized display name.
Used to provide transparency about costs associated with transfers, account actions, or other financial operations.

## Structure

`Fee`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Identifier` | `string` | Optional | The unique identifier for the fee, used for tracking and reference. |
| `FeeType` | `string` | Optional | The type of fee (e.g., "transaction", "service", "maintenance"). |
| `Description` | `string` | Optional | A human-readable description of the fee, explaining its purpose or context. |
| `Amount` | `double?` | Optional | The monetary amount of the fee. |
| `Currency` | `string` | Optional | The ISO 4217 currency code for the fee amount (e.g., "USD"). |
| `Frequency` | `string` | Optional | The frequency with which the fee is applied (e.g., "one-time", "monthly", "annual"). |
| `LocalizedDisplayName` | `string` | Optional | The localized display name for the fee, used for UI presentation in different languages or regions. |

## Example (as JSON)

```json
{
  "identifier": "identifier6",
  "feeType": "feeType2",
  "description": "description8",
  "amount": 19.6,
  "currency": "currency8"
}
```

