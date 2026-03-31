
# Card Option

Card Option – Represents a card type or option available for replacement.
Used to provide details about a specific card option, including card type, associated fee, and eligibility for free replacement.

## Structure

`CardOption`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CardType` | `string` | Optional | The type of card available for replacement (e.g., "debit", "credit", "virtual"). |
| `Fee` | `double?` | Optional | The fee amount (in USD) associated with selecting this card option for replacement. |
| `IsFreeEligible` | `bool?` | Optional | Indicates whether the card option is eligible for a free replacement. |

## Example (as JSON)

```json
{
  "cardType": "cardType4",
  "fee": 101.22,
  "isFreeEligible": false
}
```

