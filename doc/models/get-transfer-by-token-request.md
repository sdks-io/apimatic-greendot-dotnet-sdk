
# Get Transfer by Token Request

Represents a request to retrieve transfer details using a unique transfer token.
Used to securely look up a transfer by its token, typically for validation, status checks, or to display transfer information to the user.
Includes device information for risk assessment, auditing, or fraud prevention.

## Structure

`GetTransferByTokenRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Device` | [`DeviceInfo`](../../doc/models/device-info.md) | Optional | Represents device-specific information used when initiating a transfer or other sensitive operation.<br>Contains details about the device and network, such as device ID, make, model, operating system, and IP addresses.<br>Used for device identification, risk assessment, auditing, and fraud prevention. |

## Example (as JSON)

```json
{
  "device": {
    "deviceId": "deviceId6",
    "deviceMake": "deviceMake0",
    "deviceVersion": "deviceVersion4",
    "deviceOS": "deviceOS8",
    "deviceOSVersion": "deviceOSVersion2"
  }
}
```

