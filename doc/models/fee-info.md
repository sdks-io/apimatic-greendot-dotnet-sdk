
# Fee Info

Represents fee information for a product, user type, or transaction.
Contains details about fee type, amount, frequency, charge/waive counts, and guest fee information.
Used in fee info responses and related operations.

## Structure

`FeeInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TargetUserType` | `string` | Optional | The target user type for which the fee applies (e.g., "Primary", "Guest"). |
| `FeeGroup` | `string` | Optional | The group or category of the fee (e.g., "Service", "Transaction"). |
| `FeeGroupCode` | `string` | Optional | The code representing the fee group. |
| `FeeTypeKey` | `int?` | Optional | The unique key identifying the fee type. |
| `FeeType` | `string` | Optional | The name or description of the fee type. |
| `FeeAmount` | `double?` | Optional | The monetary amount of the fee. |
| `Frequency` | `string` | Optional | The frequency with which the fee is charged (e.g., "Monthly", "OneTime"). |
| `FeeChargeCount` | `int?` | Optional | The number of times the fee has been charged. |
| `PercentageAmount` | `double?` | Optional | The percentage amount for percentage-based fees. |
| `FeeWaiveCount` | `int?` | Optional | The number of times the fee has been waived. |
| `GuestFeeAmount` | `double?` | Optional | The monetary amount of the fee for guest users. |
| `GuestPercentageAmount` | `double?` | Optional | The percentage amount of the fee for guest users. |

## Example (as JSON)

```json
{
  "targetUserType": "targetUserType2",
  "feeGroup": "feeGroup4",
  "feeGroupCode": "feeGroupCode4",
  "feeTypeKey": 198,
  "feeType": "feeType6"
}
```

