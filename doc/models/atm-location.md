
# Atm Location

Represents the details of an ATM location, including name, address, geographic coordinates, and distance from a reference point.
Used in ATM locator responses to provide information about available ATM locations.

## Structure

`AtmLocation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | The name of the ATM location (e.g., bank or retail location name). |
| `Address` | `string` | Optional | The street address of the ATM location. |
| `City` | `string` | Optional | The city where the ATM is located. |
| `State` | `string` | Optional | The state or province where the ATM is located. |
| `Zip` | `string` | Optional | The postal or ZIP code for the ATM location. |
| `Country` | `string` | Optional | The country where the ATM is located. |
| `Longitude` | `string` | Optional | The longitude coordinate of the ATM location. |
| `Latitude` | `string` | Optional | The latitude coordinate of the ATM location. |
| `Distance` | `double?` | Optional | The distance from the reference point to the ATM location, typically in miles or kilometers. |

## Example (as JSON)

```json
{
  "name": "name4",
  "address": "address0",
  "city": "city4",
  "state": "state0",
  "zip": "zip8"
}
```

