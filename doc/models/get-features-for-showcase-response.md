
# Get Features for Showcase Response

Represents the response containing features available for showcase, including overdraft tier information and enrolled feature details.
Inherits from Gd.Bos.DataTransfer.Response.ResponseBase to provide standard response metadata.

## Structure

`GetFeaturesForShowcaseResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Features` | `List<string>` | Optional | Gets or sets the list of feature names available for showcase. |
| `OdTier` | [`OdTier`](../../doc/models/od-tier.md) | Optional | Represents the Overdraft (OD) tier information, including tier name, description, and cushion limit. |
| `EnrolledFeatureDetail` | [`List<EnrolledFeatureDetail>`](../../doc/models/enrolled-feature-detail.md) | Optional | Gets or sets the list of enrolled feature details, including subscription and suspension information. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "features": [
    "features1"
  ],
  "odTier": {
    "odTier": "odTier0",
    "odTierDescription": "odTierDescription2",
    "odCushionLimit": "odCushionLimit4"
  },
  "enrolledFeatureDetail": [
    {
      "features": "features4",
      "expiredDate": "2016-03-13T12:52:32.123Z",
      "startDate": "2016-03-13T12:52:32.123Z",
      "accountSubscriptionSuspensionReason": "accountSubscriptionSuspensionReason6",
      "accountSubscriptionSuspensionReasonValue": "accountSubscriptionSuspensionReasonValue2"
    },
    {
      "features": "features4",
      "expiredDate": "2016-03-13T12:52:32.123Z",
      "startDate": "2016-03-13T12:52:32.123Z",
      "accountSubscriptionSuspensionReason": "accountSubscriptionSuspensionReason6",
      "accountSubscriptionSuspensionReasonValue": "accountSubscriptionSuspensionReasonValue2"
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

