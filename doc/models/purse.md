
# Purse

Represents a purse (sub-account or balance container) associated with a user's account.
Contains identifiers, type, balances, status, goal information, interest details, and display attributes.
Used to provide detailed information about each purse, including available and ledger balances, status, and configuration for savings, spending, or other financial goals.

## Structure

`Purse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PurseIdentifier` | `string` | Optional | The unique identifier for the purse. |
| `PurseType` | `string` | Optional | The type of purse (e.g., "Savings", "Spending", "Goal"). |
| `PurseDescription` | `string` | Optional | A human-readable description of the purse. |
| `AvailableBalance` | `double?` | Optional | The available balance in the purse, representing funds that can be spent or withdrawn. |
| `LedgerBalance` | `double?` | Optional | The ledger balance in the purse, representing the total balance including pending transactions. |
| `AvailableBalanceAsOfDateTime` | `string` | Optional | The date and time when the available balance was last updated. |
| `LedgerBalanceAsOfDateTime` | `string` | Optional | The date and time when the ledger balance was last updated. |
| `IsHidden` | `bool?` | Optional | Indicates whether the purse is hidden from the user interface. |
| `Status` | `string` | Optional | The current status of the purse. |
| `GoalAmount` | `double?` | Optional | The goal amount set for the purse, if applicable (e.g., for savings goals). |
| `GoalDate` | `string` | Optional | The target date for achieving the goal amount. |
| `IconName` | `string` | Optional | The name of the icon associated with the purse for display purposes. |
| `CreateDate` | `DateTime?` | Optional | The date and time when the purse was created. |
| `ChangeDate` | `DateTime?` | Optional | The date and time when the purse was last changed or updated. |
| `PurseNumber` | `string` | Optional | The purse number, which may be used for display or reference purposes. |
| `InterestRateTierIdentifier` | `string` | Optional | The identifier for the interest rate tier applied to the purse, if applicable. |
| `InterestRateTier` | `string` | Optional | The name or description of the interest rate tier applied to the purse. |
| `InterestYieldStartDate` | `string` | Optional | The start date for interest yield calculation. |
| `InterestYieldEndDate` | `string` | Optional | The end date for interest yield calculation. |
| `Apy` | `double?` | Optional | The annual percentage yield (APY) for the purse, if applicable. |
| `PurseSubType` | `string` | Optional | The subtype of the purse, providing additional categorization (e.g., "RoundUp", "EmergencyFund"). |
| `InterestRate` | `double?` | Optional | The interest rate applied to the purse, if applicable. |
| `IsRoundUp` | `bool?` | Optional | Indicates whether the purse is configured for round-up savings functionality. |

## Example (as JSON)

```json
{
  "purseIdentifier": "purseIdentifier8",
  "purseType": "purseType4",
  "purseDescription": "purseDescription8",
  "availableBalance": 200.58,
  "ledgerBalance": 136.46
}
```

