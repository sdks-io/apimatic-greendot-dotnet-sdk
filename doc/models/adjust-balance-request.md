
# Adjust Balance Request

Represents a request to create a balance adjustment for an account.
Contains details such as adjustment identifier, amount, currency, adjustment type, description, fee, and debit-to-negative flag.
Used to initiate credits, debits, or reversals on BaaS account balances.

## Structure

`AdjustBalanceRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AdjustmentIdentifier` | `string` | Optional | The unique identifier for the adjustment request. |
| `Amount` | `double?` | Optional | The amount to adjust (positive for credit, negative for debit). |
| `Currency` | `string` | Optional | The ISO 4217 currency code for the adjustment (e.g., "USD"). |
| `AdjustmentType` | `string` | Optional | The type of adjustment (e.g., promo, disbursement, achOut, or their reversals). |
| `AdjustmentDescription` | `string` | Optional | A description for the adjustment, such as the reason or reference for the transaction. |
| `Fee` | `double?` | Optional | The fee amount associated with the adjustment, if applicable. |
| `DebitToNegative` | `bool?` | Optional | Indicates whether the adjustment allows the account to go negative (debit-to-negative). |

## Example (as JSON)

```json
{
  "adjustmentIdentifier": "adjustmentIdentifier4",
  "amount": 86.5,
  "currency": "currency8",
  "adjustmentType": "adjustmentType0",
  "adjustmentDescription": "adjustmentDescription6"
}
```

