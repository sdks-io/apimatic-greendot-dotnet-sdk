
# Delete Amm Rule Request

Represents a request to delete an Automated Money Movement (AMM) rule.
Contains the source account identifier and the unique rule ID to be deleted.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`DeleteAmmRuleRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RuleId` | `long` | Required | The unique identifier for the AMM rule to delete. |

## Example (as JSON)

```json
{
  "ruleID": 4
}
```

