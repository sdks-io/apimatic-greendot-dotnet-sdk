
# Create Affiliate Response Error Exception

Represents the response returned after creating an affiliate.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.
Contains the unique identifier for the newly created affiliate.

*This model accepts additional fields of type object.*

## Structure

`CreateAffiliateResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AffiliateIdentifier` | `string` | Optional | Gets or sets the unique identifier assigned to the created affiliate. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "affiliateIdentifier": "affiliateIdentifier0",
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

