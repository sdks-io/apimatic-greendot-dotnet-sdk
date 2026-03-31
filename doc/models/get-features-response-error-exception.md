
# Get Features Response Error Exception

Represents the response for retrieving available features and OD tier information.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetFeaturesResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Features` | `List<string>` | Optional | Gets or sets the list of available features for the user or account. |
| `OdTier` | [`OdTier`](../../doc/models/od-tier.md) | Optional | Represents the Overdraft (OD) tier information, including tier name, description, and cushion limit. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "features": [
    "features1",
    "features2",
    "features3"
  ],
  "odTier": {
    "odTier": "odTier0",
    "odTierDescription": "odTierDescription2",
    "odCushionLimit": "odCushionLimit4"
  },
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

