
# Get Cashback Reward Summary Response Error Exception

Represents the response returned after retrieving a summary of cashback rewards.
Contains a list of reward categories, total reward amount, purchase status, and feature enrollment date.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetCashbackRewardSummaryResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Categories` | [`List<CashBackRewardCategory>`](../../doc/models/cash-back-reward-category.md) | Optional | The list of cashback reward categories, each with its own reward amount, name, type, and code. |
| `RewardAmount` | `double?` | Optional | The total cashback reward amount earned by the user. |
| `HasPurchased` | `bool?` | Optional | Indicates whether the user has made a qualifying purchase for cashback rewards. |
| `FeatureEnrollDate` | `DateTime?` | Optional | The date when the cashback reward feature was enrolled, if applicable. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "categories": [
    {
      "rewardAmount": 79.9,
      "categoryName": "categoryName6",
      "categoryType": 62,
      "categoryCode": "categoryCode8"
    },
    {
      "rewardAmount": 79.9,
      "categoryName": "categoryName6",
      "categoryType": 62,
      "categoryCode": "categoryCode8"
    }
  ],
  "rewardAmount": 125.78,
  "hasPurchased": false,
  "featureEnrollDate": "2016-03-13T12:52:32.123Z",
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

