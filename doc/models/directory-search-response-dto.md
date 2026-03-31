
# Directory Search Response Dto

Represents a contact returned in a directory search response.
Contains external resource and identifier details.

## Structure

`DirectorySearchResponseDto`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Externalresource` | `string` | Optional | An external resource identifier or context related to the contact. |
| `Identifier` | [`IdentifierDirectorySearchResponse`](../../doc/models/identifier-directory-search-response.md) | Optional | Represents identifier details for a contact in a directory search response.<br>Contains token name, user names, contact info, account and payment instrument identifiers, and additional metadata. |

## Example (as JSON)

```json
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
```

