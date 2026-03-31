
# Single Commit Transfer Request Encrypted

Represents a single-commit transfer request with encrypted transfer route details.
Inherits all properties from Gd.Bos.DataTransfer.Request.SingleCommitTransferRequest.

## Structure

`SingleCommitTransferRequestEncrypted`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransferRoute` | [`TransferRouteSingleCommit`](../../doc/models/transfer-route-single-commit.md) | Optional | Represents the routing and endpoint details for a single-commit funds transfer operation.<br>Contains the transaction amount and the source and target endpoints for the transfer.<br>Used within !:SingleCommitTransferRequest to specify how and where funds should be moved in a single-step transfer. |
| `TransferIdentifier` | `string` | Optional | Required. The unique identifier for the transfer. Used for tracking, idempotency, and reference. |
| `TransferType` | `string` | Optional | Required. The type of transfer (e.g., "ACH", "A2A", "Wire"). |
| `TransferAuthorizationType` | `string` | Optional | Required. The type of authorization for the transfer (e.g., "execute", "hold"). |
| `Initiator` | `string` | Optional | Required. The identifier of the entity or user initiating the transfer. |
| `TransferDescription` | `string` | Optional | An optional description for the transfer, such as the purpose or reference for the transaction. |
| `PartnerReferenceData` | `string` | Optional | Optional. Partner-specific reference data for the transfer. |

## Example (as JSON)

```json
{
  "transferRoute": {
    "transactionAmount": 110.68,
    "sourceTransferEndpoint": {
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
    },
    "targetTransferEndpoint": {
      "transferEndPointType": "transferEndPointType0",
      "identifier": "identifier2",
      "currency": "currency0",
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
  },
  "transferIdentifier": "transferIdentifier6",
  "transferType": "transferType8",
  "transferAuthorizationType": "transferAuthorizationType2",
  "initiator": "initiator4"
}
```

