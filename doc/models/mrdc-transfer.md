
# Mrdc Transfer

Represents the details of a Mobile Remote Deposit Capture (MRDC) transfer.
Contains information about the submitted check deposit, including account and transfer identifiers,
transfer status, check deposit details, and the submission timestamp.

## Structure

`MrdcTransfer`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier of the account to which the check deposit is being made. |
| `TransferIdentifier` | `string` | Optional | The unique identifier assigned to the MRDC transfer. Used for tracking and idempotency. |
| `TransferStatus` | `string` | Optional | The current status of the MRDC transfer (e.g., "pending", "completed", "failed").<br>Indicates the processing state of the check deposit. |
| `CheckDeposit` | [`CheckDepositInfo`](../../doc/models/check-deposit-info.md) | Optional | Represents detailed information about a check deposit submitted via Mobile Remote Deposit Capture (MRDC).<br>Contains status, amount, key dates, and review or return information for the check deposit process. |
| `SubmissionDateTime` | `string` | Optional | The date and time when the check deposit was submitted, formatted as an ISO 8601 string (e.g., "2024-07-01T17:00:00Z"). |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier4",
  "transferIdentifier": "transferIdentifier8",
  "transferStatus": "transferStatus0",
  "checkDeposit": {
    "checkDepositStatus": "checkDepositStatus4",
    "checkDepositSubStatus": "checkDepositSubStatus8",
    "transactionAmount": 76.28,
    "checkSubmitDate": "checkSubmitDate4",
    "fundsAvailableDate": "fundsAvailableDate4"
  },
  "submissionDateTime": "submissionDateTime2"
}
```

