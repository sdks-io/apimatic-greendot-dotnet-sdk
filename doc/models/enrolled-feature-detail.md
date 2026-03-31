
# Enrolled Feature Detail

Represents the details of an enrolled feature, including feature name, subscription dates, and suspension/reinstatement reasons.

## Structure

`EnrolledFeatureDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Features` | `string` | Optional | Gets or sets the name of the enrolled feature. |
| `ExpiredDate` | `DateTime?` | Optional | Gets or sets the expiration date of the enrolled feature. |
| `StartDate` | `DateTime?` | Optional | Gets or sets the start date of the enrolled feature. |
| `AccountSubscriptionSuspensionReason` | `string` | Optional | Gets or sets the reason for account subscription suspension, if any. |
| `AccountSubscriptionSuspensionReasonValue` | `string` | Optional | Gets or sets the value associated with the account subscription suspension reason. |
| `AccountSubscriptionReinstatementReason` | `string` | Optional | Gets or sets the reason for account subscription reinstatement, if any. |
| `AccountSubscriptionReinstatementReasonValue` | `string` | Optional | Gets or sets the value associated with the account subscription reinstatement reason. |

## Example (as JSON)

```json
{
  "features": "features0",
  "expiredDate": "2016-03-13T12:52:32.123Z",
  "startDate": "2016-03-13T12:52:32.123Z",
  "accountSubscriptionSuspensionReason": "accountSubscriptionSuspensionReason2",
  "accountSubscriptionSuspensionReasonValue": "accountSubscriptionSuspensionReasonValue6"
}
```

