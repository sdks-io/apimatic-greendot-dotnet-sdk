
# Custom Card

Represents a custom card returned in a response.
Contains card status, activity, remaining attempts, order date, and the latest custom image.

## Structure

`CustomCard`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Optional | The current status of the custom card. |
| `IsActive` | `bool?` | Optional | Indicates whether the custom card is currently active. |
| `AttemptsRemaining` | `int?` | Optional | The number of remaining attempts for the custom card. |
| `OrderDate` | `DateTime?` | Optional | The date when the custom card was ordered. |
| `CustomImage` | [`CustomCardImage`](../../doc/models/custom-card-image.md) | Optional | Represents a custom card image returned in a response.<br>Contains image status, reason, thumbnail data, and a unique image identifier. |

## Example (as JSON)

```json
{
  "status": "status6",
  "isActive": false,
  "attemptsRemaining": 238,
  "orderDate": "2016-03-13T12:52:32.123Z",
  "customImage": {
    "imageStatus": "imageStatus0",
    "statusReason": "statusReason2",
    "thumbNail": "thumbNail0",
    "customCardImageIdentifier": "customCardImageIdentifier2"
  }
}
```

