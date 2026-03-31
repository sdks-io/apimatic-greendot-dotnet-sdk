
# Profile Data

Represents a user's personal profile data, including name, addresses, and date of birth.
Used to store and transfer user identity and contact information for onboarding, profile management, and compliance purposes.

## Structure

`ProfileData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FirstName` | `string` | Optional | The user's first name. |
| `MiddleName` | `string` | Optional | The user's middle name, if applicable. |
| `LastName` | `string` | Optional | The user's last name. |
| `Addresses` | [`List<Address>`](../../doc/models/address.md) | Optional | A list of addresses associated with the user, including mailing, residential, or other address types. |
| `LastUpdatedDateTime` | `string` | Optional | The date and time when the profile was last updated, typically in ISO 8601 format. |
| `DateOfBirth` | `string` | Optional | The user's date of birth, typically in ISO 8601 format (e.g., "YYYY-MM-DD"). |

## Example (as JSON)

```json
{
  "firstName": "firstName0",
  "middleName": "middleName2",
  "lastName": "lastName8",
  "addresses": [
    {
      "addressLine1": "addressLine16",
      "addressLine2": "addressLine24",
      "city": "city4",
      "state": "state0",
      "zipCode": "zipCode6"
    },
    {
      "addressLine1": "addressLine16",
      "addressLine2": "addressLine24",
      "city": "city4",
      "state": "state0",
      "zipCode": "zipCode6"
    }
  ],
  "lastUpdatedDateTime": "lastUpdatedDateTime4"
}
```

