
# Get Owner Data Transfer Model

Represents owner information for a business account.

## Structure

`GetOwnerDataTransferModel`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OwnerIdentifier` | `string` | Optional | The unique identifier for the owner. |
| `FirstName` | `string` | Optional | The owner's first name. |
| `MiddleName` | `string` | Optional | The owner's middle name (optional). |
| `LastName` | `string` | Optional | The owner's last name. |
| `Addresslineone` | `string` | Optional | The first line of the owner's address. |
| `Addresslinetwo` | `string` | Optional | The second line of the owner's address (optional). |
| `State` | `string` | Optional | The state or province of the owner's address. |
| `City` | `string` | Optional | The city of the owner's address. |
| `Zip` | `string` | Optional | The ZIP or postal code of the owner's address. |
| `Last4Ssn` | `string` | Optional | The last 4 digits of the owner's SSN. |
| `BirthYear` | `string` | Optional | The owner's birth year. |
| `ConfirmedIndividual` | `bool?` | Optional | Indicates whether the individual has been confirmed (e.g., for KYC or compliance). |
| `Verified` | `bool?` | Optional | Indicates whether the owner has been verified. |

## Example (as JSON)

```json
{
  "ownerIdentifier": "ownerIdentifier2",
  "firstName": "firstName6",
  "middleName": "middleName6",
  "lastName": "lastName2",
  "addresslineone": "addresslineone6"
}
```

