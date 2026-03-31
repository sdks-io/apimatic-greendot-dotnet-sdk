
# Create Token Request

Represents a request to create a token for a user or account.
Contains external resource context and detailed identifier data.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`CreateTokenRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Externalresource` | `string` | Optional | An external resource identifier or context related to the token creation. |
| `Identifier` | [`IdentifierRequestData`](../../doc/models/identifier-request-data.md) | Optional | Represents token and user identification details for a request.<br>Contains token name, user names, contact info, account and payment instrument identifiers, and additional metadata.<br>Used in token-related requests to provide comprehensive identification and context. |

## Example (as JSON)

```json
{
  "externalresource": "externalresource6",
  "identifier": {
    "tokenname": "tokenname2",
    "firstname": "firstname0",
    "lastname": "lastname6",
    "phone": "phone2",
    "email": "email4"
  }
}
```

