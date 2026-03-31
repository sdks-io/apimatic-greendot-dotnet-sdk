
# Get Ach Delivery Date Response Error Exception

Represents the response containing the expected ACH (Automated Clearing House) delivery date for a scheduled transfer.
This response is returned after requesting the funding date for an ACH Pull or ACH Out transaction, indicating when funds are expected to be available.

*This model accepts additional fields of type object.*

## Structure

`GetAchDeliveryDateResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AchDeliveryDate` | `string` | Optional | The expected funding date and time for the ACH transfer, formatted as an ISO 8601 string (e.g., "2024-07-01T17:00:00Z").<br>This value indicates when the funds will be available in the target account, based on the transfer type, schedule date, and delivery type. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "achDeliveryDate": "achDeliveryDate6",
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

