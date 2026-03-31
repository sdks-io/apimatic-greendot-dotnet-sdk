
# Owner Response

Represents the response returned after performing an owner-related operation.
Contains the unique identifier for the owner.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`OwnerResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OwnerIdentifier` | `string` | Optional | The unique identifier for the owner associated with the operation. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "ownerIdentifier": "ownerIdentifier4",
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
  ]
}
```

