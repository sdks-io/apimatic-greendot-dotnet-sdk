
# Get Custom Card Response Error Exception

Represents the response returned after retrieving custom card information.
Contains a list of custom cards with status, activity, order, and image details.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetCustomCardResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CustomCard` | [`List<CustomCard>`](../../doc/models/custom-card.md) | Optional | The list of custom cards returned by the operation.<br>Each Gd.Bos.DataTransfer.Response.ResponseObjects.CustomCard includes card status, activity, order date, and associated images. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "customCard": [
    {
      "status": "status0",
      "isActive": false,
      "attemptsRemaining": 124,
      "orderDate": "2016-03-13T12:52:32.123Z",
      "customImage": {
        "imageStatus": "imageStatus0",
        "statusReason": "statusReason2",
        "thumbNail": "thumbNail0",
        "customCardImageIdentifier": "customCardImageIdentifier2"
      }
    },
    {
      "status": "status0",
      "isActive": false,
      "attemptsRemaining": 124,
      "orderDate": "2016-03-13T12:52:32.123Z",
      "customImage": {
        "imageStatus": "imageStatus0",
        "statusReason": "statusReason2",
        "thumbNail": "thumbNail0",
        "customCardImageIdentifier": "customCardImageIdentifier2"
      }
    },
    {
      "status": "status0",
      "isActive": false,
      "attemptsRemaining": 124,
      "orderDate": "2016-03-13T12:52:32.123Z",
      "customImage": {
        "imageStatus": "imageStatus0",
        "statusReason": "statusReason2",
        "thumbNail": "thumbNail0",
        "customCardImageIdentifier": "customCardImageIdentifier2"
      }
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

