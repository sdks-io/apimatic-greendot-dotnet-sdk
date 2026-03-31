
# Get Scc Payment Response Error Exception

Represents the response returned after retrieving payment details for a Secure Credit Card (SCC) account.
Contains statement balances, payment due information, delinquency status, and past due amounts.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetSccPaymentResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `LastStatementBalance` | `double?` | Optional | The balance from the last statement issued for the SCC account. |
| `RemainingBalanceDue` | `double?` | Optional | The remaining total balance due on the SCC account. |
| `RemainingMinimumDue` | `double?` | Optional | The remaining minimum payment amount required for the SCC account. |
| `PaymentDueDate` | `string` | Optional | The due date for the next payment, formatted as a string (e.g., "yyyy-MM-dd"). |
| `LastStatementDate` | `string` | Optional | The date of the last statement issued, formatted as a string (e.g., "yyyy-MM-dd"). |
| `DaysDelinquent` | `string` | Optional | The number of days the account is delinquent, formatted as a string. |
| `LastCalculatedMinimumPayment` | `double?` | Optional | The last calculated minimum payment amount for the SCC account. |
| `TotalPastDue` | `double?` | Optional | The total amount past due on the SCC account. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "lastStatementBalance": 159.74,
  "remainingBalanceDue": 196.28,
  "remainingMinimumDue": 107.74,
  "paymentDueDate": "paymentDueDate8",
  "lastStatementDate": "lastStatementDate6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

