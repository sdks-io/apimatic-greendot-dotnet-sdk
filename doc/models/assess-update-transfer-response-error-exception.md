
# Assess Update Transfer Response Error Exception

Represents the response returned after assessing an update to a transfer.
Provides information about applicable limits that may affect the update operation, such as transaction amount, frequency, and remaining allowance.
Used to determine compliance with business rules and regulatory requirements before performing a transfer update.

*This model accepts additional fields of type object.*

## Structure

`AssessUpdateTransferResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Limits` | [`List<Limit>`](../../doc/models/limit.md) | Optional | A list of limits applicable to the transfer update, such as daily, monthly, or per-transaction limits.<br>Each limit includes type, frequency, minimum/maximum amounts, and remaining allowance. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "limits": [
    {
      "type": "type2",
      "frequency": "frequency4",
      "minimumAmount": 214.3,
      "maximumAmount": 97.48,
      "amountRemaining": 241.38
    }
  ],
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    },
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

