
# Identity

Represents an identity document or number associated with a user.

## Structure

`Identity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IdentityType` | [`IdentityType?`](../../doc/models/identity-type.md) | Optional | The type of identity document or number (e.g., SSN, passport, driving license). |
| `Last4Identity` | `string` | Optional | The last four digits or characters of the identity value (e.g., last 4 of SSN or passport number). |
| `CountryCode` | `string` | Optional | The ISO 3166-1 alpha-2 country code where the identity document was issued. |

## Example (as JSON)

```json
{
  "identityType": "ITIN",
  "last4Identity": "last4Identity4",
  "countryCode": "countryCode8"
}
```

