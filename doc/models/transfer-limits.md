
# Transfer Limits

Represents the transfer limits for a specific program or transfer type.
Includes per-transfer, daily, 7-day, and 30-day limits.

## Structure

`TransferLimits`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PerTransferLimit` | `string` | Optional | The maximum amount allowed per transfer. |
| `DailyTransferLimit` | `string` | Optional | The maximum total amount allowed for transfers in a single day. |
| `M7DayTransferLimit` | `string` | Optional | The maximum total amount allowed for transfers in a rolling 7-day period. |
| `M30DayTransferLimit` | `string` | Optional | The maximum total amount allowed for transfers in a rolling 30-day period. |

## Example (as JSON)

```json
{
  "perTransferLimit": "perTransferLimit8",
  "dailyTransferLimit": "dailyTransferLimit8",
  "7dayTransferLimit": "7dayTransferLimit6",
  "30dayTransferLimit": "30dayTransferLimit0"
}
```

