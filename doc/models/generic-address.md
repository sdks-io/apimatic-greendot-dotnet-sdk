
# Generic Address

Represents a generic address with common address fields.

## Structure

`GenericAddress`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AddressLine1` | `string` | Optional | Gets or sets the first line of the address. |
| `AddressLine2` | `string` | Optional | Gets or sets the second line of the address. |
| `City` | `string` | Optional | Gets or sets the city of the address. |
| `State` | `string` | Optional | Gets or sets the state or province of the address. |
| `ZipCode` | `string` | Optional | Gets or sets the ZIP or postal code of the address. |
| `CountryCode` | `string` | Optional | Gets or sets the country code of the address. |
| `Type` | `string` | Optional | Gets or sets the type of the address (e.g., home, work). |

## Example (as JSON)

```json
{
  "addressLine1": "addressLine12",
  "addressLine2": "addressLine20",
  "city": "city0",
  "state": "state6",
  "zipCode": "zipCode2"
}
```

