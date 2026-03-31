
# Device Verification Result

Represents the result of a device verification operation.
Contains verification status, response detail code, and a human-readable description.
Used in device verification responses to indicate the outcome and provide additional context.

## Structure

`DeviceVerificationResult`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IsVerified` | `bool?` | Optional | Indicates whether the device was successfully verified (true) or not (false). |
| `ResponseDetailCode` | `int?` | Optional | The response detail code providing additional information about the verification result. |
| `ResponseDetailDescription` | `string` | Optional | A human-readable description of the verification result or error. |

## Example (as JSON)

```json
{
  "isVerified": false,
  "responseDetailCode": 40,
  "responseDetailDescription": "responseDetailDescription6"
}
```

