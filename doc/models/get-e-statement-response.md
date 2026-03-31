
# Get E Statement Response

Represents the response containing eStatement data for an account.

## Structure

`GetEStatementResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Statements` | `string` | Optional | The electronic statement data for the account. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "statements": "statements6",
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ]
}
```

