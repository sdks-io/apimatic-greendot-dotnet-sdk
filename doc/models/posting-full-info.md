
# Posting Full Info

Represents extended posting information for a partial MRDC (Mobile Remote Deposit Capture) transaction.
Inherits basic posting details from Gd.Bos.DataTransfer.PostingInfo and adds status, funds availability, schedule change, and audit metadata.
Used to provide a complete record of posting status, funds availability, and schedule changes for check deposit transactions, supporting reconciliation, posting workflows, compliance, and audit trails.

## Structure

`PostingFullInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PostingInfoStatus` | `string` | Optional | The current status of this posting record (e.g., "Pending", "Posted", "Failed"). |
| `FundsAvailableDate` | `string` | Optional | The date when funds from this posting are available, typically in ISO 8601 format. |
| `LastChangedDateTime` | `string` | Optional | The date and time when this posting record was last changed, typically in ISO 8601 format. |
| `HasScheduleChanged` | `string` | Optional | Indicates whether the posting schedule has changed (e.g., "true", "false"). |
| `PostingInfoToken` | `string` | Optional | The unique token or identifier for this posting record. |
| `Amount` | `double?` | Optional | The amount associated with this posting record. |
| `DepositDate` | `string` | Optional | The date the deposit was made, typically in ISO 8601 format. |
| `TransferType` | `string` | Optional | The type of transfer for this posting (e.g., "Credit", "Debit"). |

## Example (as JSON)

```json
{
  "postingInfoStatus": "postingInfoStatus8",
  "fundsAvailableDate": "fundsAvailableDate0",
  "lastChangedDateTime": "lastChangedDateTime6",
  "hasScheduleChanged": "hasScheduleChanged6",
  "postingInfoToken": "postingInfoToken0"
}
```

