
# Case Device

Represents device information for a care case.
Used to capture device context when a care case is submitted, including device identifiers, make, version, OS, and OS version.

## Structure

`CaseDevice`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DeviceId` | `string` | Optional | The unique identifier of the device (e.g., serial number, UUID). |
| `DeviceMake` | `string` | Optional | The make or manufacturer of the device (e.g., Apple, Samsung). |
| `DeviceVersion` | `string` | Optional | The model or version of the device (e.g., iPhone 13, Galaxy S21). |
| `DeviceOs` | [`DeviceOs?`](../../doc/models/device-os.md) | Optional | The operating system type of the device (e.g., Web, IOS, Android). |
| `DeviceOsVersion` | `string` | Optional | The version of the device's operating system (e.g., iOS 16.1, Android 12). |

## Example (as JSON)

```json
{
  "deviceID": "deviceID6",
  "deviceMake": "deviceMake6",
  "deviceVersion": "deviceVersion0",
  "deviceOS": 0,
  "deviceOSVersion": "deviceOSVersion8"
}
```

