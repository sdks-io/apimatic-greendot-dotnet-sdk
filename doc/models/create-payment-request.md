
# Create Payment Request

Create Payment Request – Represents the data required to schedule a new bill payment to a payee.
Used to create a one-time or recurring bill payment, specifying payee, amount, schedule, and additional payment details.

## Structure

`CreatePaymentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier of the account from which the payment will be made.<br>Must be a valid GUID. |
| `PayeeIdentifier` | `string` | Optional | The unique identifier of the payee to whom the payment will be sent.<br>Must be a valid GUID. |
| `Amount` | `double?` | Optional | The amount to be paid to the payee. |
| `PaymentDate` | `string` | Optional | The date the payment is to be sent (format: yyyy-MM-dd). |
| `PaymentEndDate` | `string` | Optional | The end date for recurring payments (format: yyyy-MM-dd). Null for one-time payments. |
| `PaymentMemo` | `string` | Optional | An optional memo to include with the payment. |
| `Note` | `string` | Optional | An optional note for the payment. |
| `FrequencyType` | `string` | Optional | The frequency type for the payment (e.g., "oneTime", "weekly", "monthly"). |
| `UserIdentifier` | `string` | Optional | The unique identifier of the user scheduling the payment, if applicable. |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier8",
  "payeeIdentifier": "payeeIdentifier8",
  "amount": 178.48,
  "paymentDate": "paymentDate8",
  "paymentEndDate": "paymentEndDate8"
}
```

