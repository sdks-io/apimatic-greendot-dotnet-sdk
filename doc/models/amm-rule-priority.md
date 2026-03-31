
# Amm Rule Priority

Represents the priority configuration for an Automated Money Movement (AMM) rule.
Contains the rule identifier and its assigned priority value.
Used in requests to update AMM rule priorities for an account.

## Structure

`AmmRulePriority`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RuleId` | `long?` | Optional | The unique identifier for the AMM rule. |
| `RulePriority` | `int?` | Optional | The priority value assigned to the AMM rule.<br>Lower values typically indicate higher execution priority. |

## Example (as JSON)

```json
{
  "ruleID": 54,
  "rulePriority": 28
}
```

