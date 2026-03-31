
# Geo Location

GeoLocation – Represents a geographic location using latitude and longitude coordinates.
Used to specify the physical location for eCash partner searches, barcode generation, and other location-based operations.

## Structure

`GeoLocation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Latitude` | `double?` | Optional | The latitude component of the geographic location (in decimal degrees). |
| `Longitude` | `double?` | Optional | The longitude component of the geographic location (in decimal degrees). |

## Example (as JSON)

```json
{
  "latitude": 94.32,
  "longitude": 159.48
}
```

