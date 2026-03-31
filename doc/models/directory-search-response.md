
# Directory Search Response

Represents the response returned after performing a directory search.
Contains an array of contacts with external resource and identifier details.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`DirectorySearchResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Contacts` | [`List<DirectorySearchResponseDto>`](../../doc/models/directory-search-response-dto.md) | Optional | The array of contacts returned by the directory search.<br>Each contact includes external resource and identifier details. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "contacts": [
    {
      "externalresource": "externalresource8",
      "identifier": {
        "tokenname": "tokenname2",
        "firstname": "firstname0",
        "lastname": "lastname6",
        "phone": "phone2",
        "email": "email4"
      }
    },
    {
      "externalresource": "externalresource8",
      "identifier": {
        "tokenname": "tokenname2",
        "firstname": "firstname0",
        "lastname": "lastname6",
        "phone": "phone2",
        "email": "email4"
      }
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

