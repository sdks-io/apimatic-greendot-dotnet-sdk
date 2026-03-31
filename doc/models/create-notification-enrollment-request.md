
# Create Notification Enrollment Request

Represents a request to create a notification enrollment for an account.
Used to enable notification delivery for a specific product and set user preferences for notification types, contacts, and rules.

## Structure

`CreateNotificationEnrollmentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProductCode` | `string` | Optional | The product code for which notifications are being enrolled (e.g., "CARD", "SAVINGS").<br>Used to scope notification preferences to a specific product or service. |
| `Enrollments` | [`List<NotificationEnrollment>`](../../doc/models/notification-enrollment.md) | Optional | The list of notification enrollment preferences for the account.<br>Each entry specifies the notification type, delivery contacts, enrollment rules, start date, and frequency. |

## Example (as JSON)

```json
{
  "productCode": "productCode2",
  "enrollments": [
    {
      "notificationTypeKey": 166,
      "contacts": [
        {
          "channelType": "channelType2",
          "contactValue": "contactValue2",
          "isActive": false
        },
        {
          "channelType": "channelType2",
          "contactValue": "contactValue2",
          "isActive": false
        },
        {
          "channelType": "channelType2",
          "contactValue": "contactValue2",
          "isActive": false
        }
      ],
      "enrollmentRules": [
        {
          "attributeKey": 96,
          "attributeValue": "attributeValue8",
          "condition": "condition0",
          "isActive": false
        },
        {
          "attributeKey": 96,
          "attributeValue": "attributeValue8",
          "condition": "condition0",
          "isActive": false
        }
      ],
      "startDate": "2016-03-13T12:52:32.123Z",
      "frequency": "frequency4"
    },
    {
      "notificationTypeKey": 166,
      "contacts": [
        {
          "channelType": "channelType2",
          "contactValue": "contactValue2",
          "isActive": false
        },
        {
          "channelType": "channelType2",
          "contactValue": "contactValue2",
          "isActive": false
        },
        {
          "channelType": "channelType2",
          "contactValue": "contactValue2",
          "isActive": false
        }
      ],
      "enrollmentRules": [
        {
          "attributeKey": 96,
          "attributeValue": "attributeValue8",
          "condition": "condition0",
          "isActive": false
        },
        {
          "attributeKey": 96,
          "attributeValue": "attributeValue8",
          "condition": "condition0",
          "isActive": false
        }
      ],
      "startDate": "2016-03-13T12:52:32.123Z",
      "frequency": "frequency4"
    }
  ]
}
```

