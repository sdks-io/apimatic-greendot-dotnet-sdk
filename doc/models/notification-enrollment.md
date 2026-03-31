
# Notification Enrollment

Represents a notification enrollment configuration for an account.
Contains preferences for notification types, delivery contacts, enrollment rules, start date, and frequency.
Used to enable and manage notification delivery for specific events or account activities according to user preferences and business rules.

## Structure

`NotificationEnrollment`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `NotificationTypeKey` | `int?` | Optional | The key representing the notification type to enroll for (e.g., transaction alert, balance update).<br>Used to specify which type of notification the enrollment applies to. |
| `Contacts` | [`List<NotificationEnrollmentContact>`](../../doc/models/notification-enrollment-contact.md) | Optional | The list of contacts for notification delivery, such as email addresses or phone numbers.<br>Each contact specifies the delivery channel and contact value. |
| `EnrollmentRules` | [`List<NotificationEnrollmentRule>`](../../doc/models/notification-enrollment-rule.md) | Optional | The list of rules that govern when and how notifications are sent.<br>Each rule defines attributes, conditions, and activation status for notification delivery. |
| `StartDate` | `DateTime?` | Optional | The date when the notification enrollment becomes active.<br>Used to schedule the start of notification delivery. |
| `Frequency` | `string` | Optional | The frequency of notification delivery (e.g., "daily", "immediate", "weekly").<br>Used to control how often notifications are sent to the enrolled contacts. |

## Example (as JSON)

```json
{
  "notificationTypeKey": 92,
  "contacts": [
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
    },
    {
      "attributeKey": 96,
      "attributeValue": "attributeValue8",
      "condition": "condition0",
      "isActive": false
    }
  ],
  "startDate": "2016-03-13T12:52:32.123Z",
  "frequency": "frequency8"
}
```

