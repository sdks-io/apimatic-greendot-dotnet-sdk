
# Replace Card Option

Represents a card replacement option, including the reason for replacement and eligibility status.

## Structure

`ReplaceCardOption`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ReplaceReason` | `string` | Optional | The reason for card replacement (e.g., "lost", "stolen", "damaged"). |
| `IsEligible` | `bool?` | Optional | Indicates whether this replacement option is currently eligible for the account or payment instrument. |

## Example (as JSON)

```json
{
  "replaceReason": "replaceReason2",
  "isEligible": false
}
```

