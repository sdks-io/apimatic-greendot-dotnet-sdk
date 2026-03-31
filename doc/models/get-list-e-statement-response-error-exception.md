
# Get List E Statement Response Error Exception

Represents the response containing a list of eStatements for an account.

*This model accepts additional fields of type object.*

## Structure

`GetListEStatementResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Statements` | [`List<Statement>`](../../doc/models/statement.md) | Optional | The list of available eStatements for the account. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "statements": [
    {
      "accountIdentifier": "accountIdentifier0",
      "statementPeriod": "statementPeriod0",
      "statementPeriodStartDate": "2016-03-13T12:52:32.123Z",
      "statementPeriodEndDate": "2016-03-13T12:52:32.123Z",
      "periodStartDate": "periodStartDate2"
    },
    {
      "accountIdentifier": "accountIdentifier0",
      "statementPeriod": "statementPeriod0",
      "statementPeriodStartDate": "2016-03-13T12:52:32.123Z",
      "statementPeriodEndDate": "2016-03-13T12:52:32.123Z",
      "periodStartDate": "periodStartDate2"
    },
    {
      "accountIdentifier": "accountIdentifier0",
      "statementPeriod": "statementPeriod0",
      "statementPeriodStartDate": "2016-03-13T12:52:32.123Z",
      "statementPeriodEndDate": "2016-03-13T12:52:32.123Z",
      "periodStartDate": "periodStartDate2"
    }
  ],
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    },
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    },
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

