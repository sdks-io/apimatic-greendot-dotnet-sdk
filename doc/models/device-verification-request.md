
# Device Verification Request

Represents a request for device verification.
Contains event type, device/session details, user/account identifiers, and context information.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`DeviceVerificationRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EventType` | [`EventType`](../../doc/models/event-type.md) | Required | The event type for device verification (e.g., GuestCheckOut, Enrollment, Login, PreLoginCardActivation).<br>Uses Gd.Bos.DataTransfer.Enums.DeviceVerificationEventType to specify the verification scenario. |
| `BlackBox` | `string` | Required | The black box data containing device fingerprint or risk assessment payload.<br><br>**Constraints**: *Minimum Length*: `1` |
| `EndUserIpAddress` | `string` | Required | The IP address of the end user initiating the device verification.<br><br>**Constraints**: *Minimum Length*: `1` |
| `AccountIdentifier` | `string` | Optional | The unique identifier for the account associated with the device verification. |
| `UserIdentifier` | `string` | Optional | The unique identifier for the user associated with the device verification. |
| `TransferIdentifier` | `string` | Optional | The unique identifier for the transfer associated with the device verification, if applicable. |
| `DeviceSessionToken` | `string` | Optional | The session token for the device, used to correlate device sessions. |

## Example (as JSON)

```json
{
  "eventType": 0,
  "blackBox": "blackBox6",
  "endUserIpAddress": "endUserIpAddress6",
  "accountIdentifier": "accountIdentifier8",
  "userIdentifier": "userIdentifier0",
  "transferIdentifier": "transferIdentifier2",
  "deviceSessionToken": "deviceSessionToken6"
}
```

