
# Payment Detail

Payment Detail – Represents detailed information about a specific bill payment.
Used to provide payment attributes such as payee, status, amount, schedule, delivery, memo, note, confirmation, and frequency in payment detail responses.

## Structure

`PaymentDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PayeeIdentifier` | `string` | Optional | The unique identifier of the payee to whom the payment was made. |
| `PayeeName` | `string` | Optional | The name of the payee (merchant or person) associated with the payment. |
| `PaymentStatus` | `string` | Optional | The status of the payment (e.g., "scheduled", "processed", "failed", "canceled"). |
| `Amount` | `double?` | Optional | The amount paid to the payee. |
| `PaymentDate` | `string` | Optional | The date the payment is scheduled to be sent or was sent (format: yyyy-MM-dd). |
| `DeliveryDate` | `string` | Optional | The date the payment is expected to be delivered to the payee (format: yyyy-MM-dd). |
| `PaymentMemo` | `string` | Optional | An optional memo included with the payment. |
| `Note` | `string` | Optional | An optional note for the payment. |
| `ConfirmationNumber` | `string` | Optional | The confirmation number assigned to the payment for tracking and reference. |
| `PaymentStartDate` | `string` | Optional | The start date for recurring payments (format: yyyy-MM-dd). Null for one-time payments. |
| `PaymentEndDate` | `string` | Optional | The end date for recurring payments (format: yyyy-MM-dd). Null for one-time payments. |
| `FrequencyType` | `string` | Optional | The frequency type for the payment (e.g., "oneTime", "weekly", "monthly"). |

## Example (as JSON)

```json
{
  "payeeIdentifier": "payeeIdentifier0",
  "payeeName": "payeeName4",
  "paymentStatus": "paymentStatus0",
  "amount": 8.86,
  "paymentDate": "paymentDate4"
}
```

