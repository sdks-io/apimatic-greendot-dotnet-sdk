
# Get Adjust Account Balance Status Response

Represents the response containing the status and details of a balance adjustment.
Includes adjustment identifier, amount, currency, type, description, fee, transaction date, status, and status reason.
Used to provide full details of an adjustment's outcome and current state.

## Structure

`GetAdjustAccountBalanceStatusResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AdjustmentIdentifier` | `Guid?` | Optional | The unique identifier for the adjustment request. |
| `Amount` | `double?` | Optional | The amount of the adjustment. |
| `Currency` | `string` | Optional | The ISO 4217 currency code for the adjustment. |
| `AdjustmentType` | `string` | Optional | The type of adjustment (e.g., promo, disbursement, achOut, or their reversals). |
| `AdjustmentDescription` | `string` | Optional | A description for the adjustment. |
| `Fee` | `double?` | Optional | The fee amount associated with the adjustment, if applicable. |
| `TransactionDate` | `string` | Optional | The date and time of the adjustment transaction. |
| `AdjustmentStatus` | `string` | Optional | The status of the adjustment (e.g., "pending", "completed", "failed"). |
| `AdjustmentStatusReason` | `string` | Optional | The reason for the current adjustment status, if applicable. |
| `DebitToNegative` | `bool?` | Optional | Indicates whether the adjustment allowed the account to go negative. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "adjustmentIdentifier": "00000690-0000-0000-0000-000000000000",
  "amount": 186.54,
  "currency": "currency2",
  "adjustmentType": "adjustmentType4",
  "adjustmentDescription": "adjustmentDescription0"
}
```

