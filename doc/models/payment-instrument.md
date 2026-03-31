
# Payment Instrument

Represents a payment instrument (such as a card or payment method) associated with an account holder.
Inherits common properties from Gd.Bos.DataTransfer.PaymentInstrumentBase and adds encrypted and plain card data, as well as a unique payment identifier.
Used to provide detailed information about each payment method, including sensitive card data (encrypted or plain) and its unique identifier.

## Structure

`PaymentInstrument`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EncryptedPrivatePaymentInstrumentData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `PrivatePaymentInstrumentData` | [`PrivateCardData`](../../doc/models/private-card-data.md) | Optional | Represents sensitive card data associated with a payment instrument.<br>Contains the primary account number (PAN), card verification value (CVV), and expiration details.<br>Used to securely store and transmit card information for payment processing, typically in encrypted or restricted contexts. |
| `PaymentIdentifier` | `string` | Optional | Unique identifier for the payment (may be used for transaction tracking). |
| `PaymentInstrumentIdentifier` | `string` | Optional | Base class for payment instrument details. |
| `PaymentInstrumentType` | `string` | Optional | The type of payment instrument (e.g., "card", "virtualCard"). |
| `Status` | `string` | Optional | The current status of the payment instrument (e.g., "active", "inactive", "blocked"). |
| `StatusReasons` | [`List<StatusReason>`](../../doc/models/status-reason.md) | Optional | The list of reasons for the current status of the payment instrument. |
| `IsPinSet` | `bool?` | Optional | Indicates whether the PIN has been set for this payment instrument. |
| `Last4Pan` | `string` | Optional | The last four digits of the payment instrument's PAN (Primary Account Number). |
| `ActivatedDateTime` | `string` | Optional | The date and time when the payment instrument was activated, if applicable. |
| `CardPausedDateTime` | `string` | Optional | The date and time when the payment instrument was paused, if applicable. |
| `IssuedDateTime` | `string` | Optional | The date and time when the payment instrument was issued. |
| `IsOverIssuedDaysLimit` | `bool?` | Optional | Indicates if the instrument is over the allowed days since issuance. |
| `IsPrivateDataViewable` | `bool?` | Optional | Indicates if private card data is viewable in the response. |
| `EmbossedName` | `string` | Optional | The name embossed on the card, if applicable. |
| `CustomCardImageIdentifier` | `string` | Optional | Identifier for a custom card image, if used. |
| `PaymentInstrumentLevel` | [`PaymentInstrumentLevel?`](../../doc/models/payment-instrument-level.md) | Optional | The level of the payment instrument (e.g., personalized, nonpersonalized). |
| `ProductMaterialType` | `string` | Optional | The product material type (e.g., "plastic", "virtual"). |
| `CardIssueSource` | `string` | Optional | The source of card issuance (e.g., "online", "branch"). |
| `PaymentIdentifierBin` | `string` | Optional | The BIN (Bank Identification Number) associated with the payment instrument. |

## Example (as JSON)

```json
{
  "encryptedPrivatePaymentInstrumentData": {
    "version": "version4",
    "ephemeralPublicKey": "ephemeralPublicKey4",
    "publicKeyHash": "publicKeyHash0",
    "data": "data8"
  },
  "privatePaymentInstrumentData": {
    "pan": "pan8",
    "cvv": "cvv4",
    "expiration": {
      "month": "month6",
      "year": "year8"
    }
  },
  "paymentIdentifier": "paymentIdentifier8",
  "paymentInstrumentIdentifier": "paymentInstrumentIdentifier0",
  "paymentInstrumentType": "paymentInstrumentType8"
}
```

