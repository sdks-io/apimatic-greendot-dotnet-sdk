
# Get Experian Redirect Url Response

Represents the response containing the redirect URL for Experian authentication or data retrieval.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`GetExperianRedirectUrlResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RedirectUrl` | `string` | Optional | Gets or sets the redirect URL provided by Experian for authentication or data access. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "redirectUrl": "redirectUrl8",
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

