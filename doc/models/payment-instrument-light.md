
# Payment Instrument Light

Represents summary information for a payment instrument.

## Structure

`PaymentInstrumentLight`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `UserIdentifier` | `string` | Optional | Unique identifier for the user associated with the payment instrument. |
| `PaymentIdentifier` | `string` | Optional | Unique identifier for the payment (may be used for transaction tracking). |
| `PaymentInstrumentIdentifier` | `string` | Optional | Unique identifier for the payment instrument. |
| `PaymentInstrumentType` | `string` | Optional | The type of payment instrument (e.g., "card", "virtualCard"). |
| `Status` | `string` | Optional | The current status of the payment instrument (e.g., "active", "inactive", "blocked"). |
| `StatusReasons` | [`List<StatusReason>`](../../doc/models/status-reason.md) | Optional | The list of reasons for the current status of the payment instrument. |
| `IsPrimaryAccountHolder` | `bool?` | Optional | Indicates whether the user is the primary account holder for this payment instrument. |
| `IsPrivateDataViewable` | `bool?` | Optional | Indicates if private card data is viewable in the response. |
| `IsPinSet` | `bool?` | Optional | Indicates whether the PIN has been set for this payment instrument. |
| `Last4Pan` | `string` | Optional | The last four digits of the payment instrument's PAN (Primary Account Number). |
| `ActivatedDateTime` | `string` | Optional | The date and time when the payment instrument was activated, if applicable. |
| `IssuedDateTime` | `string` | Optional | The date and time when the payment instrument was issued. |
| `IsOverIssuedDaysLimit` | `bool?` | Optional | Indicates if the instrument is over the allowed days since issuance. |
| `CustomCardImageIdentifier` | `string` | Optional | Identifier for a custom card image, if used. |

## Example (as JSON)

```json
{
  "userIdentifier": "userIdentifier6",
  "paymentIdentifier": "paymentIdentifier6",
  "paymentInstrumentIdentifier": "paymentInstrumentIdentifier8",
  "paymentInstrumentType": "paymentInstrumentType4",
  "status": "status2"
}
```

