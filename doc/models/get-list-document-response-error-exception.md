
# Get List Document Response Error Exception

Represents the response containing a list of document statements for an account or user.

*This model accepts additional fields of type object.*

## Structure

`GetListDocumentResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DocumentStatements` | [`List<DocumentStatement>`](../../doc/models/document-statement.md) | Optional | The list of document statements available for the account or user. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "documentStatements": [
    {
      "accountIdentifier": "accountIdentifier6",
      "year": 66,
      "title": "title0"
    },
    {
      "accountIdentifier": "accountIdentifier6",
      "year": 66,
      "title": "title0"
    }
  ],
  "responseDetails": [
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

