
# Fund Fulfillment Mrdc Transfer

Represents the details of a fund fulfillment Mobile Remote Deposit Capture (MRDC) transfer.

## Structure

`FundFulfillmentMrdcTransfer`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier of the account associated with the MRDC transfer. |
| `TransferIdentifier` | `string` | Optional | The unique identifier assigned to the MRDC transfer. |
| `TransferStatus` | `string` | Optional | The current status of the MRDC transfer (e.g., "pending", "completed", "failed"). |
| `CheckAmount` | `double?` | Optional | The amount of the check submitted for deposit. |
| `CheckSubmitDate` | `string` | Optional | The date and time when the check was submitted for deposit, formatted as an ISO 8601 string. |
| `CheckReturnedDate` | `string` | Optional | The date and time when the check was returned, if applicable, formatted as an ISO 8601 string. |
| `CheckCanceledDate` | `string` | Optional | The date and time when the check deposit was canceled, if applicable, formatted as an ISO 8601 string. |
| `CheckDeclinedDate` | `string` | Optional | The date and time when the check deposit was declined, if applicable, formatted as an ISO 8601 string. |
| `RejectCode` | `string` | Optional | The code indicating the reason for rejection, if the check was rejected. |
| `RejectReason` | `string` | Optional | The reason for rejection if the check deposit was declined or returned. |
| `PostingInfos` | [`List<PartialPostingInfo>`](../../doc/models/partial-posting-info.md) | Optional | The list of partial posting information objects for the transfer. |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier6",
  "transferIdentifier": "transferIdentifier0",
  "transferStatus": "transferStatus8",
  "checkAmount": 145.06,
  "checkSubmitDate": "checkSubmitDate0"
}
```

