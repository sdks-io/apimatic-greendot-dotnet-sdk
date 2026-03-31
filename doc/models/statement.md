
# Statement

Represents an electronic statement (eStatement) for an account.

## Structure

`Statement`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier for the account associated with this statement. |
| `StatementPeriod` | `string` | Optional | The statement period identifier (e.g., "2025-06" for June 2025). |
| `StatementPeriodStartDate` | `DateTime?` | Optional | The start date of the statement period, if available. |
| `StatementPeriodEndDate` | `DateTime?` | Optional | The end date of the statement period, if available. |
| `PeriodStartDate` | `string` | Optional | The start date of the statement period as a string (typically in ISO 8601 format). |
| `PeriodEndDate` | `string` | Optional | The end date of the statement period as a string (typically in ISO 8601 format). |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier8",
  "statementPeriod": "statementPeriod2",
  "statementPeriodStartDate": "2016-03-13T12:52:32.123Z",
  "statementPeriodEndDate": "2016-03-13T12:52:32.123Z",
  "periodStartDate": "periodStartDate0"
}
```

