
# Update Transfer Endpoint

Represents the endpoint details for updating a transfer, such as the source or target of funds.
Contains information about the endpoint type, unique identifier, and card data (encrypted or unencrypted) used in the transfer update process.
Used to specify or modify the source or destination for a transfer during an update operation.

## Structure

`UpdateTransferEndpoint`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IsSource` | `bool?` | Optional | Indicates whether this endpoint is the source of funds (true) or the target (false) in the transfer. |
| `TransferEndPointType` | `string` | Optional | The type of transfer endpoint (e.g., "account", "card", "external").<br>Specifies the nature of the source or target for the transfer. |
| `Identifier` | `string` | Optional | The unique identifier for the endpoint, such as an account number, card number, or external reference. |
| `EncryptedCardData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |

## Example (as JSON)

```json
{
  "isSource": false,
  "transferEndPointType": "transferEndPointType2",
  "identifier": "identifier4",
  "encryptedCardData": {
    "version": "version8",
    "ephemeralPublicKey": "ephemeralPublicKey0",
    "publicKeyHash": "publicKeyHash4",
    "data": "data2"
  }
}
```

