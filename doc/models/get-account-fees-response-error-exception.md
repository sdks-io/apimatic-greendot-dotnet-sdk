
# Get Account Fees Response Error Exception

Represents the response containing account fee information for a specific account.

*This model accepts additional fields of type object.*

## Structure

`GetAccountFeesResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PriorMonthFee` | [`FeeValue`](../../doc/models/fee-value.md) | Optional | Represents a fee value, including the amount and the date range for which the fee applies. |
| `YearToDateFee` | [`FeeValue`](../../doc/models/fee-value.md) | Optional | Represents a fee value, including the amount and the date range for which the fee applies. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "priorMonthFee": {
    "amount": 197.02,
    "startDate": "startDate0",
    "endDate": "endDate2"
  },
  "yearToDateFee": {
    "amount": 215.5,
    "startDate": "startDate8",
    "endDate": "endDate0"
  },
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

