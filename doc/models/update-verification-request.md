
# Update Verification Request

Represents a request to update a device verification record or status.
Contains the verification request key, event type, and related identifiers.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`UpdateVerificationRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DeviceVerificationRequestKey` | `long` | Required | The unique key identifying the device verification request to update. |
| `EventType` | [`EventType`](../../doc/models/event-type.md) | Required | The event type for device verification (e.g., GuestCheckOut, Enrollment, Login, PreLoginCardActivation).<br>Uses Gd.Bos.DataTransfer.Enums.DeviceVerificationEventType to specify the verification scenario. |
| `AccountIdentifier` | `string` | Optional | The unique identifier for the account associated with the device verification. |
| `UserIdentifier` | `string` | Optional | The unique identifier for the user associated with the device verification. |
| `TransferIdentifier` | `string` | Optional | The unique identifier for the transfer associated with the device verification, if applicable. |

## Example (as JSON)

```json
{
  "deviceVerificationRequestKey": 240,
  "eventType": 0,
  "accountIdentifier": "accountIdentifier0",
  "userIdentifier": "userIdentifier8",
  "transferIdentifier": "transferIdentifier4"
}
```

