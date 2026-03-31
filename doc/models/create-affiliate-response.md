
# Create Affiliate Response

Represents the response returned after creating an affiliate.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.
Contains the unique identifier for the newly created affiliate.

## Structure

`CreateAffiliateResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AffiliateIdentifier` | `string` | Optional | Gets or sets the unique identifier assigned to the created affiliate. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "affiliateIdentifier": "affiliateIdentifier6",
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

