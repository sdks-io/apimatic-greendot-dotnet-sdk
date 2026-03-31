
# Retail Location

Represents the details of a retail location, including name, address, geographic coordinates, features, and distance from a reference point.
Used in retail locator responses to provide information about available retail locations.

## Structure

`RetailLocation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | The name of the retail location (e.g., store or partner name). |
| `Address` | `string` | Optional | The street address of the retail location. |
| `City` | `string` | Optional | The city where the retail location is situated. |
| `State` | `string` | Optional | The state or province where the retail location is situated. |
| `Zip` | `string` | Optional | The postal or ZIP code for the retail location. |
| `Country` | `string` | Optional | The country where the retail location is situated. |
| `Longitude` | `double?` | Optional | The longitude coordinate of the retail location. |
| `Latitude` | `double?` | Optional | The latitude coordinate of the retail location. |
| `Features` | `List<string>` | Optional | The list of features or services available at the retail location (e.g., "Reload", "Withdraw"). |
| `Distance` | `double?` | Optional | The distance from the reference point to the retail location, typically in miles or kilometers. |

## Example (as JSON)

```json
{
  "name": "name0",
  "address": "address6",
  "city": "city0",
  "state": "state4",
  "zip": "zip6"
}
```

