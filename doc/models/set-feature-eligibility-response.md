
# Set Feature Eligibility Response

## Structure

`SetFeatureEligibilityResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountSubscriptions` | [`List<AccountSubscription>`](../../doc/models/account-subscription.md) | Optional | - |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "accountSubscriptions": [
    {
      "featureId": "Ucb4",
      "authorizedByPartner": false,
      "greendotEligible": false
    },
    {
      "featureId": "Ucb4",
      "authorizedByPartner": false,
      "greendotEligible": false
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

