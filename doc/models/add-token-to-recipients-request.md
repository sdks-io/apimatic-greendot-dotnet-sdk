
# Add Token to Recipients Request

Represents a request to add a token to a recipient's account link.
Contains sender and linked account/token details, nickname, and program context.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`AddTokenToRecipientsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Senderaccountidentifier` | `string` | Optional | The unique identifier for the sender's account. |
| `Sendertokenname` | `string` | Optional | The token name associated with the sender's account. |
| `Linkedaccountidentifier` | `string` | Optional | The unique identifier for the linked (recipient's) account. |
| `Linkedtokenname` | `string` | Optional | The token name associated with the linked (recipient's) account. |
| `Nickname` | `string` | Optional | The nickname assigned to the recipient or account link. |

## Example (as JSON)

```json
{
  "senderaccountidentifier": "senderaccountidentifier6",
  "sendertokenname": "sendertokenname4",
  "linkedaccountidentifier": "linkedaccountidentifier6",
  "linkedtokenname": "linkedtokenname8",
  "nickname": "nickname2"
}
```

