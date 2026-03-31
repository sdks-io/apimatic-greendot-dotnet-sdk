
# Amm Rule

Represents an Automated Money Movement (AMM) rule configuration.
Contains identifiers, scheduling, transfer details, merchant categories, and associated transactions.
Used to define, manage, and execute automated money movement rules for accounts.

## Structure

`AmmRule`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RuleId` | `long?` | Optional | The unique identifier for the AMM rule. |
| `AccountId` | `Guid?` | Optional | The source account identifier associated with this rule. |
| `RuleType` | `string` | Optional | The type of rule (e.g., "RoundUp", "ScheduledTransfer"). |
| `RuleFrequency` | `string` | Optional | The frequency type of the rule (e.g., "Daily", "Weekly", "Monthly"). |
| `AmmRuleName` | `string` | Optional | The name assigned to the AMM rule. |
| `StartDate` | `DateTime?` | Optional | The start date when the rule becomes active. |
| `EndDate` | `DateTime?` | Optional | The end date when the rule expires or is deactivated. |
| `QualifyAmount` | `double?` | Optional | The qualifying amount required to trigger the rule. |
| `MaxCapAmount` | `double?` | Optional | The maximum cap amount for transfers under this rule. |
| `TargetPurseId` | `Guid?` | Optional | The target purse identifier for the transfer. |
| `TargetAccountId` | `Guid?` | Optional | The target account identifier for the transfer. |
| `ContactName` | `string` | Optional | The contact name associated with the rule or transfer. |
| `TargetHandle` | `string` | Optional | The handle (e.g., email, phone) of the transfer target. |
| `HandleType` | `string` | Optional | The type of handle used for the transfer (e.g., "Email", "Phone"). |
| `RulePriority` | `int?` | Optional | The priority of the rule for execution order. |
| `Category` | `List<int>` | Optional | The list of merchant category codes associated with the rule. |
| `FixedTransferAmount` | `double?` | Optional | The fixed transfer amount for each execution of the rule. |
| `TransferPercentage` | `double?` | Optional | The percentage of the qualifying amount to transfer. |
| `IsRoundUpTransfer` | `bool?` | Optional | Indicates whether the transfer is a round-up type. |
| `EnrollmentDate` | `DateTime?` | Optional | The date when the rule was enrolled or created. |
| `LastModifiedDate` | `DateTime?` | Optional | The date when the rule was last modified. |
| `ScheduleDay` | `int?` | Optional | The scheduled day for rule execution (e.g., day of month). |
| `Note` | `string` | Optional | Additional notes or comments about the rule. |
| `RuleStatus` | `string` | Optional | The current status of the rule (e.g., "Active", "Inactive"). |
| `Transactions` | [`List<AmmTransaction>`](../../doc/models/amm-transaction.md) | Optional | The list of transactions associated with this rule.<br>Each Gd.Bos.DataTransfer.AMMTransaction contains transaction details and status. |
| `PaymentAmountOption` | `string` | Optional | The payment amount option for the rule (e.g., "Full", "Partial"). |
| `SourceOption` | `string` | Optional | The source option for the rule (e.g., "Checking", "Savings"). |
| `TransferType` | `string` | Optional | The transfer type for the rule (e.g., "Purse", "PeerToPeer", "SccPayment"). |
| `NextExecutionDate` | `DateTime?` | Optional | The next scheduled execution date for the rule, if applicable. |

## Example (as JSON)

```json
{
  "ruleID": 98,
  "accountID": "00001e56-0000-0000-0000-000000000000",
  "ruleType": "ruleType4",
  "ruleFrequency": "ruleFrequency0",
  "ammRuleName": "ammRuleName8"
}
```

