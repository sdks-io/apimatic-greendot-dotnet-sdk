
# Get Transfer by Token Response Error Exception

Represents the response returned when retrieving transfer details using a unique transfer token.
Provides comprehensive information about the transfer, including identifiers, status, type, amount, memo, source and target details, fees, and velocity limit status.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetTransferByTokenResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransferIdentifier` | `string` | Optional | The unique identifier assigned to the transfer. Used for tracking and reference. |
| `TransferStatus` | `string` | Optional | The current status of the transfer (e.g., "pending", "completed", "failed"). |
| `TransferType` | `string` | Optional | The type of transfer (e.g., "A2A", "ACH", "Wire"). |
| `TransferStatusReason` | `string` | Optional | The reason for the current transfer status, if applicable (e.g., "insufficient funds", "limit exceeded"). |
| `TransactionAmount` | `double?` | Optional | The amount involved in the transfer. |
| `Memo` | `string` | Optional | An optional memo or note associated with the transfer. |
| `TargetInformation` | [`Consumer`](../../doc/models/consumer.md) | Optional | Represents consumer information used as the source or target in a transfer operation.<br>Contains account, purse, and personal details, as well as merchant and funding source information.<br>Used to provide context about the sender or recipient in transfer-related APIs, including display and reporting. |
| `SourceInformation` | [`Consumer`](../../doc/models/consumer.md) | Optional | Represents consumer information used as the source or target in a transfer operation.<br>Contains account, purse, and personal details, as well as merchant and funding source information.<br>Used to provide context about the sender or recipient in transfer-related APIs, including display and reporting. |
| `Fees` | [`List<Fee>`](../../doc/models/fee.md) | Optional | A list of fees applied to the transfer, including type, amount, currency, and description. |
| `VelocityLimitStatus` | `string` | Optional | The velocity limit status for the transfer, indicating if any transfer frequency or amount limits have been reached. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "transferIdentifier": "transferIdentifier2",
  "transferStatus": "transferStatus6",
  "transferType": "transferType6",
  "transferStatusReason": "transferStatusReason6",
  "transactionAmount": 231.54,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

