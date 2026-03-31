
# Get Notification Enrollment Response Error Exception

Represents the response returned after retrieving notification enrollment details for an account.
Contains the account identifier and a list of notification enrollments, each with preferences, contacts, rules, and scheduling information.
Used to provide the current notification enrollment configuration and status for a specific account within a partner program.

*This model accepts additional fields of type object.*

## Structure

`GetNotificationEnrollmentResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier of the account whose notification enrollment details are returned.<br>Used to correlate the response with the requested account. |
| `Enrollments` | [`List<NotificationEnrollment>`](../../doc/models/notification-enrollment.md) | Optional | The list of notification enrollments for the account.<br>Each enrollment contains notification type, delivery contacts, rules, start date, and frequency. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier8",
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
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

