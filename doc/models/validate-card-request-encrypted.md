
# Validate Card Request Encrypted

Represents a request to validate a payment instrument using encrypted card data.

## Structure

`ValidateCardRequestEncrypted`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EncryptedPrivatePaymentInstrumentData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `PaymentInstrumentIdentifier` | `string` | Optional | The unique identifier for the payment instrument (e.g., card) to be validated. |
| `Last4Ssn` | `string` | Optional | The last four digits of the Social Security Number (SSN) for identity verification. |
| `IsExpirationDateOptional` | `bool?` | Optional | Indicates whether the expiration date is optional for this validation request. |
| `IncludeClosedAccountAndCard` | `bool?` | Optional | Indicates whether to include closed accounts and cards in the validation process. |

## Example (as JSON)

```json
{
  "encryptedPrivatePaymentInstrumentData": {
    "version": "version4",
    "ephemeralPublicKey": "ephemeralPublicKey4",
    "publicKeyHash": "publicKeyHash0",
    "data": "data8"
  },
  "paymentInstrumentIdentifier": "paymentInstrumentIdentifier2",
  "last4Ssn": "last4Ssn0",
  "isExpirationDateOptional": false,
  "includeClosedAccountAndCard": false
}
```

