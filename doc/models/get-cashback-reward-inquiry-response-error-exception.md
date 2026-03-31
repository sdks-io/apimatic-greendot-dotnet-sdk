
# Get Cashback Reward Inquiry Response Error Exception

Represents the response returned after inquiring about cashback reward redemption eligibility and details.
Contains redemption eligibility, redeemable items, amounts, period and cycle information, and account identifiers.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetCashbackRewardInquiryResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EligibleForRedeem` | `bool?` | Optional | Indicates whether the account is eligible to redeem cashback rewards. |
| `RedeemableRedemptionList` | [`List<RedemptionItem>`](../../doc/models/redemption-item.md) | Optional | The list of redeemable redemption items, each representing a cashback reward period or transaction. |
| `RedeemableAmount` | `double?` | Optional | The total amount currently available for redemption. |
| `AccountIdentifier` | `string` | Optional | The unique identifier for the account associated with the cashback reward inquiry. |
| `FinishedPeriodAmount` | `double?` | Optional | The total cashback reward amount for finished periods. |
| `UnFinishedPeriodAmount` | `double?` | Optional | The total cashback reward amount for unfinished periods. |
| `TotalRedeemedAmount` | `double?` | Optional | The total amount of cashback rewards that have already been redeemed. |
| `PeriodInMonths` | `int?` | Optional | The number of months in the cashback reward period. |
| `YearlyCapableAmount` | `double?` | Optional | The maximum amount eligible for cashback rewards per year. |
| `NextRedemptionGenerationDate` | `DateTime?` | Optional | The date when the next redemption will be generated, if applicable. |
| `RemainingCapableAmount` | `double?` | Optional | The remaining amount eligible for cashback rewards in the current period or year. |
| `AccruedCycleMonths` | `int?` | Optional | The number of months accrued in the current reward cycle. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "eligibleForRedeem": false,
  "redeemableRedemptionList": [
    {
      "cashBackRewardBusinessProcessKey": 252,
      "startDate": "2016-03-13T12:52:32.123Z",
      "endDate": "2016-03-13T12:52:32.123Z",
      "creditDebit": 214,
      "cashBackRewardAmount": 178.46
    },
    {
      "cashBackRewardBusinessProcessKey": 252,
      "startDate": "2016-03-13T12:52:32.123Z",
      "endDate": "2016-03-13T12:52:32.123Z",
      "creditDebit": 214,
      "cashBackRewardAmount": 178.46
    },
    {
      "cashBackRewardBusinessProcessKey": 252,
      "startDate": "2016-03-13T12:52:32.123Z",
      "endDate": "2016-03-13T12:52:32.123Z",
      "creditDebit": 214,
      "cashBackRewardAmount": 178.46
    }
  ],
  "redeemableAmount": 71.82,
  "accountIdentifier": "accountIdentifier6",
  "finishedPeriodAmount": 84.26,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

