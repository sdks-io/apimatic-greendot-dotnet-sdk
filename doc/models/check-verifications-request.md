
# Check Verifications Request

Represents a request to check the verification status of a contact using a verification code.
Used to validate user-provided codes for contact verification processes.

## Structure

`CheckVerificationsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ContactVerificationIdentifier` | `string` | Optional | Gets or sets the unique identifier for the contact verification process.<br>Used to correlate the verification code with the specific contact verification instance. |
| `VerificationCode` | `string` | Optional | Gets or sets the verification code provided by the user.<br>Used to validate the contact verification process. |

## Example (as JSON)

```json
{
  "contactVerificationIdentifier": "contactVerificationIdentifier8",
  "verificationCode": "verificationCode4"
}
```

