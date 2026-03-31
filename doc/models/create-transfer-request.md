
# Create Transfer Request

Create Transfer Request – Represents the data required to initiate a generic transfer.
Used to request a transfer between source and destination URIs for a given account and transfer identifier.

## Structure

`CreateTransferRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SourceUri` | `string` | Optional | The URI of the source for the transfer. |
| `DestinationUri` | `string` | Optional | The URI of the destination for the transfer. |
| `Currency` | `string` | Optional | The currency code for the transfer (e.g., "USD"). |
| `Amount` | `string` | Optional | The amount to transfer. |
| `Description` | `string` | Optional | The description of the transfer. |
| `TransactionDate` | `string` | Optional | The date of the transaction (format: yyyy-MM-dd). |

## Example (as JSON)

```json
{
  "sourceUri": "sourceUri6",
  "destinationUri": "destinationUri0",
  "currency": "currency4",
  "amount": "amount2",
  "description": "description4"
}
```

