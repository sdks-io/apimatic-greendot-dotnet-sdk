
# Replace Card Delivery Option

Represents a delivery option for a card replacement, including the delivery method and eligibility status.

## Structure

`ReplaceCardDeliveryOption`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DeliveryMethod` | `string` | Optional | The delivery method for the replacement card (e.g., "standard", "express"). |
| `IsEligible` | `bool?` | Optional | Indicates whether this delivery option is currently eligible for the account or payment instrument. |

## Example (as JSON)

```json
{
  "deliveryMethod": "deliveryMethod2",
  "isEligible": false
}
```

