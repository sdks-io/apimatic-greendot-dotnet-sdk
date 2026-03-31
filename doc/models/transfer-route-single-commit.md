
# Transfer Route Single Commit

Represents the routing and endpoint details for a single-commit funds transfer operation.
Contains the transaction amount and the source and target endpoints for the transfer.
Used within !:SingleCommitTransferRequest to specify how and where funds should be moved in a single-step transfer.

## Structure

`TransferRouteSingleCommit`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransactionAmount` | `double?` | Optional | The amount to be transferred in the transaction. |
| `SourceTransferEndpoint` | [`TransferEndpointSingleCommit`](../../doc/models/transfer-endpoint-single-commit.md) | Optional | Represents the endpoint details for a single-commit funds transfer operation.<br>Contains endpoint type, identifier, currency, and optionally encrypted card, bank account, and user data.<br>Used to specify the source or target endpoint for a single-step transfer, supporting secure transmission of sensitive payment and user information. |
| `TargetTransferEndpoint` | [`TransferEndpointSingleCommit`](../../doc/models/transfer-endpoint-single-commit.md) | Optional | Represents the endpoint details for a single-commit funds transfer operation.<br>Contains endpoint type, identifier, currency, and optionally encrypted card, bank account, and user data.<br>Used to specify the source or target endpoint for a single-step transfer, supporting secure transmission of sensitive payment and user information. |

## Example (as JSON)

```json
{
  "transactionAmount": 186.22,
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
}
```

