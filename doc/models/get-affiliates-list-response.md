
# Get Affiliates List Response

Represents the response containing a list of affiliates for the API.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.
Used to return multiple affiliate records in response to a list request.

## Structure

`GetAffiliatesListResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Affiliates` | [`List<Affiliate>`](../../doc/models/affiliate.md) | Optional | The list of affiliates returned in the response. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "affiliates": [
    {
      "affiliateName": "affiliateName4",
      "affiliateIdentifier": "affiliateIdentifier6",
      "affiliateOnboardingStatus": "Pending",
      "addressLine1": "addressLine12",
      "addressLine2": "addressLine20"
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
  ]
}
```

