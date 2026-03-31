
# Tracking

Represents tracking information for an order, including the provider and tracking number.

## Structure

`Tracking`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Provider` | `string` | Optional | Gets or sets the name of the tracking provider (e.g., FedEx, UPS). |
| `TrackingNumber` | `string` | Optional | Gets or sets the tracking number assigned by the provider. |

## Example (as JSON)

```json
{
  "provider": "provider0",
  "trackingNumber": "trackingNumber6"
}
```

