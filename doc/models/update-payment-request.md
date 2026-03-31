
# Update Payment Request

Update Payment Request – Represents the data required to update the details of a scheduled bill payment.
Used to update payment attributes such as amount, schedule, memo, and frequency for a specific payment and account.

## Structure

`UpdatePaymentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier of the account associated with the payment.<br>Must be a valid GUID. |
| `PaymentIdentifier` | `string` | Optional | The unique identifier of the payment to update.<br>Must be a valid GUID. |
| `Amount` | `double?` | Optional | The new amount to be paid to the payee. |
| `PaymentDate` | `string` | Optional | The new date the payment is to be sent (format: yyyy-MM-dd). |
| `PaymentEndDate` | `string` | Optional | The new end date for recurring payments (format: yyyy-MM-dd). Null for one-time payments. |
| `FrequencyType` | `string` | Optional | The new frequency type for the payment (e.g., "oneTime", "weekly", "monthly"). |
| `PaymentMemo` | `string` | Optional | An optional memo to include with the payment. |
| `Note` | `string` | Optional | An optional note for the payment. |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier0",
  "paymentIdentifier": "paymentIdentifier4",
  "amount": 212.2,
  "paymentDate": "paymentDate0",
  "paymentEndDate": "paymentEndDate0"
}
```

