
# Create Amm Rule Request

Represents a request to create an Automated Money Movement (AMM) rule.
Contains identifiers, scheduling, transfer details, configuration, and options for the new AMM rule.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`CreateAmmRuleRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RuleType` | `string` | Required | The type of rule to create (e.g., "RoundUp", "ScheduledTransfer").<br><br>**Constraints**: *Minimum Length*: `1` |
| `RuleFrequency` | `string` | Required | The frequency type of the rule (e.g., "Daily", "Weekly", "Monthly").<br><br>**Constraints**: *Minimum Length*: `1` |
| `AmmRuleName` | `string` | Optional | The name assigned to the AMM rule. |
| `StartDate` | `DateTime` | Required | The start date when the rule becomes active. |
| `EndDate` | `DateTime?` | Optional | The end date when the rule expires or is deactivated. |
| `QualifyAmount` | `double` | Required | The qualifying amount required to trigger the rule. |
| `MaxCapAmount` | `double?` | Optional | The maximum cap amount for transfers under this rule. |
| `TargetPurseId` | `Guid?` | Optional | The target purse identifier for the transfer. |
| `TargetAccountId` | `Guid?` | Optional | The target account identifier for the transfer. |
| `ContactName` | `string` | Optional | The contact name associated with the rule or transfer. |
| `TargetHandle` | `string` | Optional | The handle (e.g., email, phone) of the transfer target. |
| `HandleType` | `string` | Required | The type of handle used for the transfer (e.g., "Email", "Phone").<br><br>**Constraints**: *Minimum Length*: `1` |
| `RulePriority` | `int?` | Optional | The priority of the rule for execution order. |
| `Category` | `List<int>` | Optional | The list of merchant category codes associated with the rule. |
| `FixedTransferAmount` | `double?` | Optional | The fixed transfer amount for each execution of the rule. |
| `TransferPercentage` | `double?` | Optional | The percentage of the qualifying amount to transfer. |
| `IsRoundUpTransfer` | `bool?` | Optional | Indicates whether the transfer is a round-up type. |
| `ScheduleDay` | `int?` | Optional | The scheduled day for rule execution (e.g., day of month). |
| `Note` | `string` | Optional | Additional notes or comments about the rule. |
| `TransferType` | `string` | Optional | The transfer type for the rule (e.g., "Purse", "PeerToPeer", "SccPayment"). |
| `PaymentAmountOption` | `string` | Optional | The payment amount option for the rule (e.g., "Full", "Partial"). |
| `SourceOption` | `string` | Optional | The source option for the rule (e.g., "Checking", "Savings"). |
| `TimezoneOffset` | `int?` | Optional | The timezone offset for rule execution, if applicable. |
| `IsEdit` | `bool?` | Optional | Indicates whether this request is for editing an existing rule. |
| `PreRuleId` | `long?` | Optional | The previous rule ID, used when editing or replacing an existing rule. |

## Example (as JSON)

```json
{
  "ruleType": "ruleType8",
  "ruleFrequency": "ruleFrequency4",
  "ammRuleName": "ammRuleName2",
  "startDate": "2016-03-13T12:52:32.123Z",
  "endDate": "2016-03-13T12:52:32.123Z",
  "qualifyAmount": 182.14,
  "maxCapAmount": 220.02,
  "targetPurseID": "00001dfa-0000-0000-0000-000000000000",
  "targetAccountID": "0000054e-0000-0000-0000-000000000000",
  "handleType": "handleType4"
}
```

