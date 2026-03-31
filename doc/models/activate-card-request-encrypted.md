
# Activate Card Request Encrypted

Represents a request to activate a payment instrument using encrypted card and identity data.

## Structure

`ActivateCardRequestEncrypted`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EncryptedPrivatePaymentInstrumentData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `EncryptedIdentifyingData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `Last4Ssn` | `string` | Optional | The last four digits of the Social Security Number (SSN) for identity verification. |
| `PaymentInstrumentIdentifier` | `string` | Optional | The unique identifier for the payment instrument (e.g., card) to be activated. |

## Example (as JSON)

```json
{
  "encryptedPrivatePaymentInstrumentData": {
    "version": "version4",
    "ephemeralPublicKey": "ephemeralPublicKey4",
    "publicKeyHash": "publicKeyHash0",
    "data": "data8"
  },
  "encryptedIdentifyingData": {
    "version": "version4",
    "ephemeralPublicKey": "ephemeralPublicKey4",
    "publicKeyHash": "publicKeyHash0",
    "data": "data8"
  },
  "last4Ssn": "last4Ssn8",
  "paymentInstrumentIdentifier": "paymentInstrumentIdentifier0"
}
```

