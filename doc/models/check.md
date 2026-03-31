
# Check

Represents a check image submission, including geolocation, image data, and device information.
Contains latitude and longitude for where the check was captured, front and back images of the check, image format, and device metadata.
Used in remote deposit capture, check processing, or fraud prevention workflows to provide all necessary data for check validation and risk assessment.

## Structure

`Check`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Latitude` | `double?` | Optional | The latitude coordinate where the check image was captured. |
| `Longitude` | `double?` | Optional | The longitude coordinate where the check image was captured. |
| `FrontImage` | `string` | Optional | The base64-encoded image data of the front side of the check. |
| `BackImage` | `string` | Optional | The base64-encoded image data of the back side of the check. |
| `ImageFormat` | `int?` | Optional | The format of the check images (e.g., 1 = JPEG, 2 = PNG). |
| `DeviceInfo` | [`DeviceInfo`](../../doc/models/device-info.md) | Optional | Represents device-specific information used when initiating a transfer or other sensitive operation.<br>Contains details about the device and network, such as device ID, make, model, operating system, and IP addresses.<br>Used for device identification, risk assessment, auditing, and fraud prevention. |

## Example (as JSON)

```json
{
  "latitude": 9.32,
  "longitude": 244.48,
  "frontImage": "frontImage2",
  "backImage": "backImage8",
  "imageFormat": 10
}
```

