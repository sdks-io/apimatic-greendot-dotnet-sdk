
# Validate Identity Request

Represents a request to validate a user's identity information for compliance and verification purposes.
Contains the user and account identifiers, along with the identity hash code to be validated.
Used in the Validate Identity API to confirm the user's identity against stored or provided data as part of KYC (Know Your Customer) or onboarding processes.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`ValidateIdentityRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IdentityHashCode` | `string` | Optional | The hash code of the user's identity information to be validated. |

## Example (as JSON)

```json
{
  "identityHashCode": "identityHashCode2"
}
```

