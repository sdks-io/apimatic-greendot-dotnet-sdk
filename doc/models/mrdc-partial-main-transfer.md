
# Mrdc Partial Main Transfer

Represents the main transfer record for a partial MRDC (Mobile Remote Deposit Capture) transaction.
Contains account and transfer identifiers, check amount, status, key event dates, rejection reason, and posting information.
Used to track and communicate the state and details of a check deposit transaction, supporting reconciliation, posting workflows, compliance, and audit trails.

## Structure

`MrdcPartialMainTransfer`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier of the account associated with the check deposit. |
| `TransferIdentifier` | `string` | Optional | The unique identifier for this check deposit transfer. |
| `CheckAmount` | `double?` | Optional | The amount of the check being deposited. |
| `TransferStatus` | `string` | Optional | The current status of the check deposit transfer (e.g., "Pending", "Completed", "Returned"). |
| `CheckReturnedDate` | `string` | Optional | The date the check was returned, if applicable. |
| `CheckCanceledDate` | `string` | Optional | The date the check was canceled, if applicable. |
| `CheckDeclinedDate` | `string` | Optional | The date the check was declined, if applicable. |
| `RejectReason` | `string` | Optional | The reason the check was rejected, if applicable. |
| `CheckSubmitDate` | `string` | Optional | The date the check was submitted for deposit. |
| `PostingInfos` | [`List<PostingFullInfo>`](../../doc/models/posting-full-info.md) | Optional | A list of posting information records for the transaction, including posting status, funds availability, and schedule changes. |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier0",
  "transferIdentifier": "transferIdentifier4",
  "checkAmount": 211.9,
  "transferStatus": "transferStatus4",
  "checkReturnedDate": "checkReturnedDate4"
}
```

