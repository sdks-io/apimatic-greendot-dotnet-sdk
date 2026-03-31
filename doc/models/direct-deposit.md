
# Direct Deposit

Represents a direct deposit transaction record.

## Structure

`DirectDeposit`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AchCategory` | `string` | Optional | The ACH category key for the direct deposit. |
| `AchTranCode` | `string` | Optional | The ACH transaction code for the direct deposit. |
| `IsEarlyDirectDeposit` | `bool?` | Optional | Indicates if the direct deposit was received early. |
| `AchBatchEntryStatus` | `string` | Optional | The ACH batch entry status key for the direct deposit. |
| `Amount` | `double?` | Optional | The amount of the direct deposit. |
| `TransactionDate` | `string` | Optional | The transaction date of the direct deposit. |
| `FundEffectiveDate` | `string` | Optional | The effective date when the funds become available. |
| `AchValidationFailureCode` | `string` | Optional | The ACH validation failure code key, if applicable. |
| `CoName` | `string` | Optional | The company name associated with the direct deposit. |
| `CoEntryDescription` | `string` | Optional | The company entry description for the direct deposit. |
| `CoId` | `string` | Optional | The company ID associated with the direct deposit. |
| `CustomerIdentifier` | `string` | Optional | The customer identifier for the direct deposit recipient. |
| `CustomerName` | `string` | Optional | The customer name for the direct deposit recipient. |
| `TraceNumber` | `string` | Optional | The ACH trace number for the direct deposit. |
| `OriginatingDfiid` | `string` | Optional | The originating DFI (Depository Financial Institution) ID for the direct deposit. |

## Example (as JSON)

```json
{
  "achCategory": "achCategory6",
  "achTranCode": "achTranCode0",
  "isEarlyDirectDeposit": false,
  "achBatchEntryStatus": "achBatchEntryStatus8",
  "amount": 100.04
}
```

