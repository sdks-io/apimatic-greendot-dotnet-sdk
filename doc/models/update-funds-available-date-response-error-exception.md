
# Update Funds Available Date Response Error Exception

Represents the response returned after updating the funds available date for a Mobile Remote Deposit Capture (MRDC) transfer.
This response indicates whether the update operation was successful and includes standard response details such as status, messages, and request identifiers.

*This model accepts additional fields of type object.*

## Structure

`UpdateFundsAvailableDateResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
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

