
# Identity Types

Represents an identity type record associated with a payment instrument or user.

## Structure

`IdentityTypes`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CreatedDateTime` | `DateTime?` | Optional | The date and time when this identity type record was created. |
| `IdentityType` | [`IdentityType1?`](../../doc/models/identity-type-1.md) | Optional | The type of identity associated with this record (e.g., SSN, passport, driver's license). |
| `CountryCode` | `string` | Optional | The Country Code for given identity type associated with this record (e.g., USA, MEX). |

## Example (as JSON)

```json
{
  "createdDateTime": "2016-03-13T12:52:32.123Z",
  "identityType": "ITIN",
  "countryCode": "countryCode8"
}
```

