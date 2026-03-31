
# E Gift Get Life Time Rewards Response

Represents the response for retrieving the total lifetime rewards earned from eGift activities.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`EGiftGetLifeTimeRewardsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TotalRewardsEarned` | `double?` | Optional | Gets or sets the total amount of rewards earned by the user over their lifetime from eGift activities. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "totalRewardsEarned": 137.68,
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
  ]
}
```

