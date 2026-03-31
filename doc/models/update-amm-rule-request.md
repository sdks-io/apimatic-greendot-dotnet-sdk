
# Update Amm Rule Request

Represents a request to update an Automated Money Movement (AMM) rule.
Contains identifiers, scheduling, transfer details, and configuration for the AMM rule to be updated.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`UpdateAmmRuleRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RuleId` | `long` | Required | The unique identifier for the AMM rule to update. |
| `AmmRuleName` | `string` | Optional | The name assigned to the AMM rule. |
| `StartDate` | `DateTime?` | Optional | The start date when the rule becomes active. |
| `EndDate` | `DateTime?` | Optional | The end date when the rule expires or is deactivated. |
| `MaxCapAmount` | `double?` | Optional | The maximum cap amount for transfers under this rule. |
| `RulePriority` | `int?` | Optional | The priority of the rule for execution order. |
| `FixedTransferAmount` | `double?` | Optional | The fixed transfer amount for each execution of the rule. |
| `TransferPercentage` | `double?` | Optional | The percentage of the qualifying amount to transfer. |
| `ScheduleDay` | `int?` | Optional | The scheduled day for rule execution (e.g., day of month). |
| `RuleFrequency` | `string` | Optional | The frequency type of the rule (e.g., "Daily", "Weekly", "Monthly"). |

## Example (as JSON)

```json
{
  "ruleID": 220,
  "ammRuleName": "ammRuleName4",
  "startDate": "2016-03-13T12:52:32.123Z",
  "endDate": "2016-03-13T12:52:32.123Z",
  "maxCapAmount": 152.76,
  "rulePriority": 118
}
```

