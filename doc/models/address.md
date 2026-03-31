
# Address

Container for address information, including street, city, state, postal code, and metadata.
Used for storing and transferring user or account address details.

## Structure

`Address`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AddressLine1` | `string` | Optional | The first line of the street address (e.g., house number and street name). |
| `AddressLine2` | `string` | Optional | The second line of the street address (e.g., apartment, suite, unit, building, floor, etc.). |
| `City` | `string` | Optional | The city or locality of the address. |
| `State` | `string` | Optional | The state, province, or region of the address. |
| `ZipCode` | `string` | Optional | The postal or ZIP code for the address. |
| `County` | `string` | Optional | The county or district of the address, if applicable. |
| `CountryCode` | `string` | Optional | The ISO country code (e.g., "US" for United States). |
| `Type` | `string` | Optional | The type of address (e.g., "home", "work", "mailing"). |
| `IsDefault` | `bool?` | Optional | Indicates whether this address is the default address for the user or account. |
| `IsVerified` | `bool?` | Optional | Indicates whether this address has been verified (e.g., by postal service or user confirmation). |
| `IsReturned` | `bool?` | Optional | Indicates whether mail sent to this address has been returned as undeliverable. |
| `LastUpdatedDateTime` | `string` | Optional | The date and time when the address was last updated, typically in ISO 8601 format. |

## Example (as JSON)

```json
{
  "addressLine1": "addressLine10",
  "addressLine2": "addressLine28",
  "city": "city8",
  "state": "state4",
  "zipCode": "zipCode0"
}
```

