
# Update Amm Rule Status Request

Represents a request to update the status of an Automated Money Movement (AMM) rule.
Contains the source account identifier, rule ID, new status, and optional end date.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`UpdateAmmRuleStatusRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RuleStatus` | [`RuleStatus?`](../../doc/models/rule-status.md) | Optional | The new status to set for the AMM rule (e.g., Active, Inactive, Expiring, Completed, Paused).<br>Uses Gd.Bos.DataTransfer.Enums.AMMRuleStatus to specify the rule status. |
| `EndDate` | `DateTime?` | Optional | The end date for the AMM rule, if applicable.<br>Used when expiring or completing a rule. |

## Example (as JSON)

```json
{
  "ruleStatus": "expiring",
  "endDate": "2016-03-13T12:52:32.123Z"
}
```

