
# Check Deposit Info

Represents detailed information about a check deposit submitted via Mobile Remote Deposit Capture (MRDC).
Contains status, amount, key dates, and review or return information for the check deposit process.

## Structure

`CheckDepositInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CheckDepositStatus` | `string` | Optional | The current status of the check deposit (e.g., "pending", "completed", "returned", "canceled").<br>Indicates the overall processing state of the check deposit. |
| `CheckDepositSubStatus` | `string` | Optional | A more granular sub-status for the check deposit, providing additional detail about the current state or any issues. |
| `TransactionAmount` | `double?` | Optional | The amount of the check that was deposited, in the currency specified by the parent request (e.g., "USD"). |
| `CheckSubmitDate` | `string` | Optional | The date and time when the check was submitted for deposit, formatted as an ISO 8601 string (e.g., "2024-07-01T17:00:00Z"). |
| `FundsAvailableDate` | `string` | Optional | The date and time when the deposited funds are expected to become available, formatted as an ISO 8601 string. |
| `DepositDate` | `string` | Optional | The date and time when the check was actually deposited into the account, formatted as an ISO 8601 string. |
| `LastChangedDateTime` | `DateTime?` | Optional | The date and time when the check deposit status was last updated, formatted as an ISO 8601 string. |
| `CheckReturnedDate` | `string` | Optional | The date and time when the check was returned, if applicable, formatted as an ISO 8601 string. |
| `CheckCanceledDate` | `string` | Optional | The date and time when the check deposit was canceled, if applicable, formatted as an ISO 8601 string. |
| `CheckDeclinedDate` | `string` | Optional | The date and time when the check deposit was declined, if applicable, formatted as an ISO 8601 string. |
| `RejectReason` | `string` | Optional | The reason for rejection if the check deposit was declined or returned (e.g., "insufficient funds", "duplicate check"). |
| `HasScheduleChanged` | `string` | Optional | Indicates whether the funds availability schedule has changed ("true" or "false"). |
| `IsManualReview` | `bool?` | Optional | Indicates whether the check deposit is under manual review (true if a manual review is required). |
| `IsInstantFund` | `bool?` | Optional | Indicates whether the check deposit was processed as an instant fund (true if funds were made available instantly). |

## Example (as JSON)

```json
{
  "checkDepositStatus": "checkDepositStatus2",
  "checkDepositSubStatus": "checkDepositSubStatus6",
  "transactionAmount": 86.36,
  "checkSubmitDate": "checkSubmitDate6",
  "fundsAvailableDate": "fundsAvailableDate2"
}
```

