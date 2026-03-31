
# Transfer

Represents an ACH or account transfer, including identifiers, status, transaction details, and bank account metadata.
Used to communicate the state and details of a transfer operation for reporting, tracking, and reconciliation purposes.
Supports business logic for ACH processing, returns, delivery estimation, and compliance.

## Structure

`Transfer`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AchTransferType` | `string` | Optional | The type of ACH transfer (e.g., "Credit", "Debit", "PPD", "CCD"). |
| `TransferIdentifier` | `string` | Optional | The unique identifier for this transfer. |
| `AccountIdentifier` | `string` | Optional | The unique identifier of the account associated with the transfer. |
| `SubmissionDateTime` | `DateTime?` | Optional | The date and time when the transfer was submitted. |
| `TransactionAmount` | `double?` | Optional | The amount of the transaction. |
| `AchTransferStatus` | `string` | Optional | The current status of the ACH transfer (e.g., "Pending", "Completed", "Returned"). |
| `ReturnDateTime` | `DateTime?` | Optional | The date and time when the transfer was returned, if applicable. |
| `ReturnReasonCode` | `string` | Optional | The reason code for a returned transfer, if applicable. |
| `ReturnStatus` | `string` | Optional | The status of the returned transfer, if applicable. |
| `ExpectedDeliveryDate` | `DateTime?` | Optional | The expected delivery date and time for the transfer, if available. |
| `BankAccountType` | `string` | Optional | The type of bank account involved in the transfer (e.g., "Checking", "Savings"). |
| `InstitutionName` | `string` | Optional | The name of the financial institution associated with the bank account. |
| `Last4BankAccountNumber` | `string` | Optional | The last four digits of the bank account number involved in the transfer. |

## Example (as JSON)

```json
{
  "achTransferType": "achTransferType0",
  "transferIdentifier": "transferIdentifier6",
  "accountIdentifier": "accountIdentifier2",
  "submissionDateTime": "2016-03-13T12:52:32.123Z",
  "transactionAmount": 253.78
}
```

