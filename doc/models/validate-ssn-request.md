
# Validate Ssn Request

Represents a request to validate a user's Social Security Number (SSN) for identity verification and compliance purposes.
Contains the user and account identifiers, along with the SSN hash code to be validated.
Used in the Validate SSN API to confirm the user's SSN against stored or provided data as part of KYC (Know Your Customer) processes.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`ValidateSsnRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SsnHashCode` | `string` | Optional | The hash code of the user's Social Security Number (SSN) to be validated. |

## Example (as JSON)

```json
{
  "ssnHashCode": "ssnHashCode6"
}
```

