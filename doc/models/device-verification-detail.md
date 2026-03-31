
# Device Verification Detail

Represents the details of a device used for verification.
Contains device token, type, model, and browser type information.
Used in device verification requests and responses.

## Structure

`DeviceVerificationDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DeviceToken` | `string` | Required | The token uniquely identifying the device. |
| `DeviceType` | `string` | Required | The type of device (e.g., "Mobile", "Desktop", "Tablet"). |
| `DeviceModel` | `string` | Required | The model of the device (e.g., "iPhone 13", "Galaxy S21"). |
| `BrowserType` | `string` | Required | The type of browser used on the device (e.g., "Chrome", "Safari", "Edge"). |

## Example (as JSON)

```json
{
  "deviceToken": "deviceToken4",
  "deviceType": "deviceType6",
  "deviceModel": "deviceModel0",
  "browserType": "browserType6"
}
```

