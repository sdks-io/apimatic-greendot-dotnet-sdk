
# Transfer Route 2

Represents the routing and endpoint details for a funds transfer operation.
Contains information about the transaction amount, description, fee handling, and the source and target endpoints.
Used for transfers between accounts, cards, or external endpoints, supporting a variety of transfer types such as A2A, B2C, and partner-initiated transfers.

## Structure

`TransferRoute2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransactionDescription` | `string` | Optional | Optional. A description for the transaction, such as the purpose or reference for the transfer. |
| `TransactionAmount` | `double?` | Optional | Required. The amount to transfer, in the currency specified by the endpoints (typically "USD"). |
| `WaiveFee` | `bool?` | Optional | Optional. Flag to specify whether to waive all calculated fees for this transfer request.<br>If true, no fees will be applied to the transaction. |
| `FeeDefinitionOverride` | [`FeeDefinitionOverride`](../../doc/models/fee-definition-override.md) | Optional | - |
| `SourceTransferEndpoint` | [`TransferEndpoint`](../../doc/models/transfer-endpoint.md) | Optional | - |
| `TargetTransferEndpoint` | [`TransferEndpoint`](../../doc/models/transfer-endpoint.md) | Optional | - |

## Example (as JSON)

```json
{
  "transactionDescription": "peerPayment",
  "transactionAmount": 1.0,
  "waiveFee": false,
  "feeDefinitionOverride": {
    "fixedFeeAmount": 122.64,
    "percentageFeeAmount": 80.02,
    "minFeeAmount": 62.9,
    "maxFeeAmount": 222.26
  },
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
  }
}
```

