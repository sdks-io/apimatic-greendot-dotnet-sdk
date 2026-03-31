
# Delivery Address

Represents a delivery address including contact information and location details.

## Structure

`DeliveryAddress`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ContactName` | `string` | Required | Gets or sets the name of the contact person for the delivery. |
| `AddressLine1` | `string` | Required | Gets or sets the first line of the delivery address. |
| `AddressLine2` | `string` | Required | Gets or sets the second line of the delivery address. |
| `City` | `string` | Required | Gets or sets the city of the delivery address. |
| `State` | `string` | Required | Gets or sets the state or province of the delivery address. |
| `PostalCode` | `string` | Required | Gets or sets the postal code of the delivery address. |
| `Country` | `string` | Required | Gets or sets the country of the delivery address. |
| `Residential` | `string` | Optional | Gets or sets a value indicating whether the address is residential. |

## Example (as JSON)

```json
{
  "contactName": "contactName8",
  "addressLine1": "addressLine16",
  "addressLine2": "addressLine24",
  "city": "city4",
  "state": "state0",
  "postalCode": "postalCode4",
  "country": "country8",
  "residential": "residential4"
}
```

