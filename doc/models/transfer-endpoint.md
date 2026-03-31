
# Transfer Endpoint

## Structure

`TransferEndpoint`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransferEndPointType` | `string` | Optional | Required: TransferEndpointType. |
| `Identifier` | `string` | Optional | Required: Unique identifier of the purse that the transfer is going to. |
| `Currency` | `string` | Optional | Optional:<br><br><ul><li>If a currency code is provided in the request payload, it must be a valid 3-character ISO code and be valid for the program for which the call is made.</li><li>Currency is optional and will default to USD if not provided.</li><li>Only USD is supported for all programs.</li></ul><br> |
| `EncryptedCardData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `EncryptedBankAccount` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `Check` | [`Check`](../../doc/models/check.md) | Optional | Represents a check image submission, including geolocation, image data, and device information.<br>Contains latitude and longitude for where the check was captured, front and back images of the check, image format, and device metadata.<br>Used in remote deposit capture, check processing, or fraud prevention workflows to provide all necessary data for check validation and risk assessment. |
| `HandleData` | [`HandleData`](../../doc/models/handle-data.md) | Optional | Represents user handle and display information for identity, lookup, or display purposes.<br>Contains the user's unique handle, first name, last name, and username.<br>Used to transfer or present user identity data in data transfer operations, APIs, or UI contexts. |

## Example (as JSON)

```json
{
  "transferEndPointType": "account",
  "identifier": "{{accountIdentifierSource}}",
  "currency": "USD",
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

