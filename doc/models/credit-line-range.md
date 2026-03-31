
# Credit Line Range

Represents the minimum and maximum credit line values for a Secure Credit Card (SCC) account.
Used to indicate the eligible credit line range determined during enrollment or account management.

## Structure

`CreditLineRange`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MinCreditLine` | `int?` | Optional | The minimum credit line amount that can be assigned to the account. |
| `MaxCreditLine` | `int?` | Optional | The maximum credit line amount that can be assigned to the account. |

## Example (as JSON)

```json
{
  "minCreditLine": 212,
  "maxCreditLine": 182
}
```

