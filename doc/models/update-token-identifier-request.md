
# Update Token Identifier Request

Represents a request to update a token identifier for an account.
Contains account and token details, status, and external resource context.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`UpdateTokenIdentifierRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `Guid?` | Optional | The unique identifier for the account associated with the token update. |
| `TokenName` | `string` | Optional | The new or updated token name to be assigned. |
| `Status` | `string` | Optional | The status of the token update operation (e.g., "Active", "Inactive", "Pending"). |
| `ExternalResource` | `string` | Optional | An external resource identifier or context related to the token update. |

## Example (as JSON)

```json
{
  "accountIdentifier": "00000d3c-0000-0000-0000-000000000000",
  "tokenName": "tokenName0",
  "status": "status8",
  "externalResource": "externalResource4"
}
```

