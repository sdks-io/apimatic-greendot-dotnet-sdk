
# Get List Document Response

Represents the response containing a list of document statements for an account or user.

## Structure

`GetListDocumentResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DocumentStatements` | [`List<DocumentStatement>`](../../doc/models/document-statement.md) | Optional | The list of document statements available for the account or user. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "documentStatements": [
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
  ]
}
```

