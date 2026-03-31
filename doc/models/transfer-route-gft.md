
# Transfer Route Gft

Represents the routing and endpoint details for a Green Dot Funds Transfer (GFT) operation.
Contains the transaction amount, description, fee override options, partner reference data, and both source and target endpoints for the transfer.
Used within Gd.Bos.DataTransfer.Request.GFTTransferRequest to specify how and where funds should be moved, as well as any fee or partner-specific overrides for the transaction.

## Structure

`TransferRouteGft`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransactionAmount` | `double?` | Optional | The amount to be transferred in the transaction. |
| `TransactionDescription` | `string` | Optional | An optional description for the transaction, such as the purpose or reference for the transfer. |
| `WaiveFee` | `bool?` | Optional | Optional. Flag to specify whether to waive all calculated fees for this transfer request. |
| `FeeDefinitionOverride` | [`FeeDefinitionOverrideGft`](../../doc/models/fee-definition-override-gft.md) | Optional | Represents override values for fee calculations in a Green Dot Funds Transfer (GFT) operation.<br>Allows custom specification of fixed, percentage, minimum, and maximum fee amounts for a transfer,<br>enabling dynamic adjustment of fees based on business rules or partner agreements.<br>Used within Gd.Bos.DataTransfer.Request.TransferRouteGFT to override default fee definitions for a specific transfer request. |
| `PartnerReferenceData` | `string` | Optional | Optional. Partner-specific reference data for the transfer. |
| `SourceTransferEndPoint` | [`TransferEndpointGft`](../../doc/models/transfer-endpoint-gft.md) | Optional | Represents the endpoint details for a Green Dot Funds Transfer (GFT) operation.<br>Contains information about the endpoint type, unique identifier, currency, and optional handle data for the source or target of the transfer.<br>Used within Gd.Bos.DataTransfer.Request.TransferRouteGFT to specify the source or destination account or entity for the transfer. |
| `TargetTransferEndPoint` | [`TransferEndpointGft`](../../doc/models/transfer-endpoint-gft.md) | Optional | Represents the endpoint details for a Green Dot Funds Transfer (GFT) operation.<br>Contains information about the endpoint type, unique identifier, currency, and optional handle data for the source or target of the transfer.<br>Used within Gd.Bos.DataTransfer.Request.TransferRouteGFT to specify the source or destination account or entity for the transfer. |

## Example (as JSON)

```json
{
  "transactionAmount": 231.16,
  "transactionDescription": "transactionDescription6",
  "waiveFee": false,
  "feeDefinitionOverride": {
    "fixedFeeAmount": 122.64,
    "percentageFeeAmount": 80.02,
    "minFeeAmount": 62.9,
    "maxFeeAmount": 222.26
  },
  "partnerReferenceData": "partnerReferenceData4"
}
```

