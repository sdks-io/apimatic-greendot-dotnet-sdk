
# Device Verification Response Error Exception

Represents the response returned after verifying a device.
Contains device verification details, verification result, and the request key.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`DeviceVerificationResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DeviceVerificationDetail` | [`DeviceVerificationDetail`](../../doc/models/device-verification-detail.md) | Optional | Represents the details of a device used for verification.<br>Contains device token, type, model, and browser type information.<br>Used in device verification requests and responses. |
| `DeviceVerificationResult` | [`DeviceVerificationResult`](../../doc/models/device-verification-result.md) | Optional | Represents the result of a device verification operation.<br>Contains verification status, response detail code, and a human-readable description.<br>Used in device verification responses to indicate the outcome and provide additional context. |
| `DeviceVerificationRequestKey` | `long?` | Optional | The unique key identifying the device verification request. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "deviceVerificationDetail": {
    "deviceToken": "deviceToken2",
    "deviceType": "deviceType0",
    "deviceModel": "deviceModel6",
    "browserType": "browserType0"
  },
  "deviceVerificationResult": {
    "isVerified": false,
    "responseDetailCode": 50,
    "responseDetailDescription": "responseDetailDescription4"
  },
  "deviceVerificationRequestKey": 58,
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

