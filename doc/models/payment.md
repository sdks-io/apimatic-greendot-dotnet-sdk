
# Payment

Payment – Represents detailed information about a bill payment associated with an account.
Used to provide payment attributes such as identifiers, status, amount, schedule, confirmation, and frequency in payment list and detail responses.

## Structure

`Payment`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PayeeIdentifier` | `string` | Optional | The unique identifier of the payee to whom the payment was made. |
| `PayeeName` | `string` | Optional | The name of the payee (merchant or person) associated with the payment. |
| `PaymentIdentifier` | `string` | Optional | The unique identifier assigned to the payment. |
| `PaymentStatus` | [`PaymentStatus?`](../../doc/models/payment-status.md) | Optional | The status of the payment (e.g., Scheduled, Canceled, Failed, InProcess, Processed, UnApproved).<br>See Gd.Bos.DataTransfer.Payment.PaymentStatus. |
| `Amount` | `double?` | Optional | The amount paid to the payee. |
| `PaymentDate` | `string` | Optional | The date the payment is scheduled to be sent or was sent (format: yyyy-MM-dd). |
| `ConfirmationNumber` | `string` | Optional | The confirmation number assigned to the payment for tracking and reference. |
| `PaymentStartDate` | `string` | Optional | The start date for recurring payments (format: yyyy-MM-dd). Null for one-time payments. |
| `PaymentEndDate` | `string` | Optional | The end date for recurring payments (format: yyyy-MM-dd). Null for one-time payments. |
| `FrequencyType` | `string` | Optional | The frequency type for the payment (e.g., "oneTime", "weekly", "monthly"). |

## Example (as JSON)

```json
{
  "payeeIdentifier": "payeeIdentifier6",
  "payeeName": "payeeName0",
  "paymentIdentifier": "paymentIdentifier4",
  "paymentStatus": "failed",
  "amount": 116.1
}
```

