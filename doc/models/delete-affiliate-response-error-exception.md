
# Delete Affiliate Response Error Exception

Represents the response for deleting an affiliate.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.
Contains the affiliate data that was deleted.

*This model accepts additional fields of type object.*

## Structure

`DeleteAffiliateResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Affiliate` | [`Affiliate`](../../doc/models/affiliate.md) | Optional | Represents an affiliate entity with onboarding status and address information.<br>Used in API responses to convey affiliate details. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "affiliate": {
    "affiliateName": "affiliateName4",
    "affiliateIdentifier": "affiliateIdentifier6",
    "affiliateOnboardingStatus": "Denied",
    "addressLine1": "addressLine18",
    "addressLine2": "addressLine20"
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

