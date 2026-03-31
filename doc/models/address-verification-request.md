
# Address Verification Request

Represents a request to verify an address.
Contains address details such as address lines, city, state, and zip code.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`AddressVerificationRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AddressLine1` | `string` | Optional | Required. The first line of the address (e.g., street address). |
| `AddressLine2` | `string` | Optional | Optional. The second line of the address (e.g., apartment, suite, unit, building, floor, etc.). |
| `City` | `string` | Optional | Required. The city associated with the address. |
| `State` | `string` | Optional | Required. The state or province associated with the address. |
| `ZipCode` | `string` | Optional | Required. The postal or zip code for the address. |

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

