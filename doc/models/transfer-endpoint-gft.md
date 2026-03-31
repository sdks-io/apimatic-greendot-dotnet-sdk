
# Transfer Endpoint Gft

Represents the endpoint details for a Green Dot Funds Transfer (GFT) operation.
Contains information about the endpoint type, unique identifier, currency, and optional handle data for the source or target of the transfer.
Used within Gd.Bos.DataTransfer.Request.TransferRouteGFT to specify the source or destination account or entity for the transfer.

## Structure

`TransferEndpointGft`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransferEndPointType` | `string` | Optional | The type of transfer endpoint (e.g., "account", "card", "external").<br>Specifies the nature of the source or target for the transfer. |
| `Identifier` | `string` | Optional | The unique identifier for the endpoint, such as an account number, card number, or external reference. |
| `Currency` | `string` | Optional | The ISO 4217 currency code for the transfer (e.g., "USD"). |

## Example (as JSON)

```json
{
  "transferEndPointType": "transferEndPointType4",
  "identifier": "identifier6",
  "currency": "currency6"
}
```

