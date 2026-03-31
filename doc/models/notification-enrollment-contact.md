
# Notification Enrollment Contact

Represents a contact method for notification delivery in a notification enrollment.
Contains the delivery channel type, contact value (such as email address, phone number, or device token), and activation status.
Used to specify where and how notifications should be sent for enrolled notification types and user preferences.

## Structure

`NotificationEnrollmentContact`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ChannelType` | `string` | Optional | The type of delivery channel for the notification (e.g., "email", "sms", "push").<br>Determines how the notification will be sent to the contact. |
| `ContactValue` | `string` | Optional | The value of the contact for notification delivery (e.g., email address, phone number, device token).<br>Used as the destination for sending notifications. |
| `IsActive` | `bool?` | Optional | Indicates whether this contact is currently active for notification delivery.<br>If true, notifications will be sent to this contact; if false, delivery is disabled. |

## Example (as JSON)

```json
{
  "channelType": "channelType2",
  "contactValue": "contactValue2",
  "isActive": false
}
```

