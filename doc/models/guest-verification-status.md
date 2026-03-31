
# Guest Verification Status

Represents the status of a guest verification process.

## Structure

`GuestVerificationStatus`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OfacStatus` | `string` | Optional | Gets or sets the OFAC screening status for the guest.<br>Indicates whether the guest passed or failed the OFAC check. |
| `VerificationStatus` | `string` | Optional | Gets or sets the overall verification status for the guest.<br>Indicates the result of the guest verification process. |

## Example (as JSON)

```json
{
  "ofacStatus": "ofacStatus4",
  "verificationStatus": "verificationStatus8"
}
```

