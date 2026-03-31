
# Create Transfers

Represents the details of a funds transfer created via the API.
Contains the unique transfer identifier and the current status of the transfer.
Used in transfer-related responses to provide tracking and status information for the initiated transaction.

## Structure

`CreateTransfers`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransferIdentifier` | `string` | Optional | The unique identifier assigned to the transfer. This value is used for tracking, idempotency, and reference in subsequent operations. |
| `TransferStatus` | `string` | Optional | The current status of the transfer (e.g., "pending", "completed", "failed").<br>Indicates the processing state of the transfer. |
| `TransferType` | `string` | Optional | The current type of the transfer (e.g., "purse", "peerTransfer", "sccFunding", "IFTLoad").<br>Indicates the processing type of the transfer. |

## Example (as JSON)

```json
{
  "transferIdentifier": "transferIdentifier6",
  "transferStatus": "transferStatus2",
  "transferType": "transferType2"
}
```

