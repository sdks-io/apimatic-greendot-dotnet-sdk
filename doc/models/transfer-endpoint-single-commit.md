
# Transfer Endpoint Single Commit

Represents the endpoint details for a single-commit funds transfer operation.
Contains endpoint type, identifier, currency, and optionally encrypted card, bank account, and user data.
Used to specify the source or target endpoint for a single-step transfer, supporting secure transmission of sensitive payment and user information.

## Structure

`TransferEndpointSingleCommit`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransferEndPointType` | `string` | Optional | The type of transfer endpoint (e.g., "card", "account", "external"). |
| `Identifier` | `string` | Optional | The unique identifier for the endpoint (such as card number, account number, or external reference). |
| `Currency` | `string` | Optional | The currency code (e.g., "USD") for the transfer. |
| `EncryptedCardData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `EncryptedBankAccount` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `EncryptedUserData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |

## Example (as JSON)

```json
{
  "transferEndPointType": "transferEndPointType6",
  "identifier": "identifier8",
  "currency": "currency4",
  "encryptedCardData": {
    "version": "version8",
    "ephemeralPublicKey": "ephemeralPublicKey0",
    "publicKeyHash": "publicKeyHash4",
    "data": "data2"
  },
  "encryptedBankAccount": {
    "version": "version6",
    "ephemeralPublicKey": "ephemeralPublicKey2",
    "publicKeyHash": "publicKeyHash8",
    "data": "data0"
  }
}
```

