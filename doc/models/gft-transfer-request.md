
# Gft Transfer Request

Represents a request to initiate a Green Dot Funds Transfer (GFT) operation.
Contains all required and optional information for processing a GFT transfer, including transfer identifiers, type, initiator, route details, and fraud data.
Supports various transfer types such as debit card transfers, B2C disbursements, partner account transfers, and account-to-account transfers.
Used to submit a new transfer request through the Transfers API, providing routing, fee, and verification details as needed.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`GftTransferRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransferId` | `string` | Optional | Required. If the transaction is initiated through the Transfers API, the transferIdentifier that uniquely identifies the initiating transfer is included. |
| `TransferType` | `string` | Optional | Required. The type of GFT transfer.<br>Use TransferType A2AOut for Debit Card transfers.<br>Use TransferType DisbursementExternal for B2C Disbursements.<br>Use TransferType PartnerA2A for partner account to account transfers.<br>Use TransferType A2A for account to account transfers. |
| `Initiator` | `string` | Optional | The identifier of the entity or user initiating the transfer. |
| `TransferRoute` | [`TransferRouteGft`](../../doc/models/transfer-route-gft.md) | Optional | Represents the routing and endpoint details for a Green Dot Funds Transfer (GFT) operation.<br>Contains the transaction amount, description, fee override options, partner reference data, and both source and target endpoints for the transfer.<br>Used within Gd.Bos.DataTransfer.Request.GFTTransferRequest to specify how and where funds should be moved, as well as any fee or partner-specific overrides for the transaction. |
| `AccountHolderIdentifier` | `string` | Optional | Optional. Account Holder Identifier for Forter verification. |
| `FraudData` | `object` | Optional | Optional. Fraud data for Forter verification. |

## Example (as JSON)

```json
{
  "transferId": "00000000-0000-0000-0000-000000000000",
  "transferType": "A2AOut",
  "initiator": "initiator0",
  "transferRoute": {
    "transactionAmount": 110.68,
    "transactionDescription": "transactionDescription4",
    "waiveFee": false,
    "feeDefinitionOverride": {
      "fixedFeeAmount": 122.64,
      "percentageFeeAmount": 80.02,
      "minFeeAmount": 62.9,
      "maxFeeAmount": 222.26
    },
    "partnerReferenceData": "partnerReferenceData6"
  },
  "accountHolderIdentifier": "accountHolderIdentifier2"
}
```

