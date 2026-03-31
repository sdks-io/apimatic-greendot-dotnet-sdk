
# Get Cashback Reward Obs Inquiry Response Error Exception

Represents the response returned after inquiring about OBS (Online Banking Service) cashback reward details.
Contains account identifier, yearly and period amounts, redeemable and finished amounts, and cycle information.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetCashbackRewardObsInquiryResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier (UID or GUID) for the account associated with the cashback reward inquiry. |
| `YearlyCapableAmount` | `double?` | Optional | The maximum amount eligible for cashback rewards per year. |
| `RedeemableAmount` | `double?` | Optional | The total amount currently available for redemption. |
| `FinishedPeriodAmount` | `double?` | Optional | The total cashback reward amount for finished periods. |
| `UnFinishedPeriodAmount` | `double?` | Optional | The total cashback reward amount for unfinished periods. |
| `RemainingCapableAmount` | `double?` | Optional | The remaining amount eligible for cashback rewards in the current period or year. |
| `PeriodInMonths` | `int?` | Optional | The number of months in the cashback reward period. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier0",
  "yearlyCapableAmount": 154.32,
  "redeemableAmount": 221.56,
  "finishedPeriodAmount": 234.0,
  "unFinishedPeriodAmount": 189.96,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

