
# Get Experian Opt in Response

Represents the response for retrieving Experian Opt-In and Boost status.
Inherits from Gd.Bos.DataTransfer.Response.ResponseBase to provide standard response metadata and details.

## Structure

`GetExperianOptInResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OptIn` | `bool?` | Optional | Indicates whether the user has opted in to Experian services. |
| `Boost` | `bool?` | Optional | Indicates whether the Experian Boost feature is enabled for the user. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "optIn": false,
  "boost": false,
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ]
}
```

