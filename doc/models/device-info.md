
# Device Info

Represents device-specific information used when initiating a transfer or other sensitive operation.
Contains details about the device and network, such as device ID, make, model, operating system, and IP addresses.
Used for device identification, risk assessment, auditing, and fraud prevention.

## Structure

`DeviceInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DeviceId` | `string` | Optional | The unique identifier assigned to the device (e.g., device UUID or hardware ID).<br>Used to uniquely identify the device making the request. |
| `DeviceMake` | `string` | Optional | The make or manufacturer of the device (e.g., "Apple", "Samsung", "Dell"). |
| `DeviceVersion` | `string` | Optional | The model or version of the device (e.g., "iPhone 14", "Galaxy S22", "Latitude 7420"). |
| `DeviceOs` | `string` | Optional | The operating system running on the device (e.g., "iOS", "Android", "Windows"). |
| `DeviceOsVersion` | `string` | Optional | The version of the operating system running on the device (e.g., "16.4", "13", "11 Pro"). |
| `IpAddress` | `string` | Optional | The IP address of the device as detected by the application or device itself.<br>Used for geolocation, risk analysis, and fraud prevention. |
| `CustomerIp` | `string` | Optional | The customer’s public IP address as seen by the server or network edge.<br>May be used for additional risk analysis or logging. |

## Example (as JSON)

```json
{
  "deviceId": "deviceId8",
  "deviceMake": "deviceMake2",
  "deviceVersion": "deviceVersion6",
  "deviceOS": "deviceOS0",
  "deviceOSVersion": "deviceOSVersion4"
}
```

