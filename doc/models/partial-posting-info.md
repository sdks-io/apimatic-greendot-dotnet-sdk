
# Partial Posting Info

Represents details about a partial posting for a fund fulfillment MRDC transfer.

## Structure

`PartialPostingInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PostingInfoToken` | `string` | Optional | The unique token identifying this posting. |
| `PostingInfoStatus` | `string` | Optional | The status of this posting (e.g., "pending", "completed"). |
| `Amount` | `double?` | Optional | The amount associated with this posting. |
| `DepositDate` | `string` | Optional | The date and time when the deposit was made, formatted as an ISO 8601 string. |
| `FundsAvailableDate` | `string` | Optional | The date and time when the funds became available, formatted as an ISO 8601 string. |
| `TransferType` | `string` | Optional | The type of transfer for this posting (e.g., "credit", "debit"). |

## Example (as JSON)

```json
{
  "postingInfoToken": "postingInfoToken4",
  "postingInfoStatus": "postingInfoStatus2",
  "amount": 162.32,
  "depositDate": "depositDate4",
  "fundsAvailableDate": "fundsAvailableDate4"
}
```

