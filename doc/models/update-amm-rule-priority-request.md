
# Update Amm Rule Priority Request

Represents a request to update the priorities of Automated Money Movement (AMM) rules for an account.
Contains the source account identifier and a list of rule priorities to update.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`UpdateAmmRulePriorityRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RulePriorities` | [`List<AmmRulePriority>`](../../doc/models/amm-rule-priority.md) | Required | The list of AMM rule priorities to update.<br>Each Gd.Bos.DataTransfer.AMMRulePriority includes the rule ID and the new priority value. |

## Example (as JSON)

```json
{
  "rulePriorities": [
    {
      "ruleID": 34,
      "rulePriority": 48
    }
  ]
}
```

