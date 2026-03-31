
# Dollar Value

Represents a dollar value, which can be either a variable value (with a range) or a set of fixed values.

## Structure

`DollarValue`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IsVariableValue` | `bool?` | Optional | Gets or sets a value indicating whether the dollar value is variable (uses a range) or fixed (uses a set of amounts). |
| `RangeValues` | [`RangeValues`](../../doc/models/range-values.md) | Optional | Represents a range of dollar values with a base and maximum amount. |
| `FixedValues` | [`FixedValues`](../../doc/models/fixed-values.md) | Optional | Represents a set of fixed dollar amounts. |

## Example (as JSON)

```json
{
  "isVariableValue": false,
  "rangeValues": {
    "baseValueAmount": 143.84,
    "maxValueAmount": 35.2
  },
  "fixedValues": {
    "amounts": [
      70.28,
      70.29
    ]
  }
}
```

