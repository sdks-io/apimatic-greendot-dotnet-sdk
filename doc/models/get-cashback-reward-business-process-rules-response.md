
# Get Cashback Reward Business Process Rules Response

Represents the response returned after retrieving cashback reward business process rules.
Contains a list of business process rules that define cashback reward categories, features, percentages, and limits.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`GetCashbackRewardBusinessProcessRulesResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BusinessProcessRules` | [`List<CashBackRewardBusinessProcessRule>`](../../doc/models/cash-back-reward-business-process-rule.md) | Optional | The list of cashback reward business process rules, each describing a category, feature, reward percentage, and optional limits. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "businessProcessRules": [
    {
      "categoryName": "categoryName8",
      "categoryType": 46,
      "categoryCode": "categoryCode0",
      "feature": "feature4",
      "percentage": 8.18
    },
    {
      "categoryName": "categoryName8",
      "categoryType": 46,
      "categoryCode": "categoryCode0",
      "feature": "feature4",
      "percentage": 8.18
    },
    {
      "categoryName": "categoryName8",
      "categoryType": 46,
      "categoryCode": "categoryCode0",
      "feature": "feature4",
      "percentage": 8.18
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

