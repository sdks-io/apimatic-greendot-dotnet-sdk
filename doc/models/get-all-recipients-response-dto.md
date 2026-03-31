
# Get All Recipients Response Dto

Represents a recipient returned in the get all recipients response.
Contains identification and contact details for the recipient.

## Structure

`GetAllRecipientsResponseDto`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Identifier` | [`IdentifierData`](../../doc/models/identifier-data.md) | Optional | Represents token and user identification details for a response.<br>Contains token name, user names, contact info, account and payment instrument identifiers, and additional metadata.<br>Used in token-related responses to provide comprehensive identification and context. |

## Example (as JSON)

```json
{
  "identifier": {
    "tokenname": "tokenname2",
    "firstname": "firstname0",
    "lastname": "lastname6",
    "phone": "phone2",
    "email": "email4"
  }
}
```

