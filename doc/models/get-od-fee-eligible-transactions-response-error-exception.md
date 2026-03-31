
# Get Od Fee Eligible Transactions Response Error Exception

Represents the response containing a list of transactions eligible for Overdraft (OD) fee assessment.
Inherits from Gd.Bos.DataTransfer.Response.ResponseBase to provide standard response metadata.

*This model accepts additional fields of type object.*

## Structure

`GetOdFeeEligibleTransactionsResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OdFeeEligibleTransaction` | [`List<OdFeeEligibleTransaction>`](../../doc/models/od-fee-eligible-transaction.md) | Optional | Gets or sets the list of transactions that are eligible for OD fee assessment. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "odFeeEligibleTransaction": [
    {
      "transactionIdentifier": "transactionIdentifier4",
      "transactionDate": "2016-03-13T12:52:32.123Z",
      "gracePeriodEnd": "2016-03-13T12:52:32.123Z",
      "feeAmount": 9.16
    },
    {
      "transactionIdentifier": "transactionIdentifier4",
      "transactionDate": "2016-03-13T12:52:32.123Z",
      "gracePeriodEnd": "2016-03-13T12:52:32.123Z",
      "feeAmount": 9.16
    },
    {
      "transactionIdentifier": "transactionIdentifier4",
      "transactionDate": "2016-03-13T12:52:32.123Z",
      "gracePeriodEnd": "2016-03-13T12:52:32.123Z",
      "feeAmount": 9.16
    }
  ],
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

