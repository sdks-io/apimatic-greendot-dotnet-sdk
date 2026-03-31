
# Get All Recipient Request

Represents a request to retrieve all recipients for an account.
Contains identification details and program context.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`GetAllRecipientRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Identifier` | [`GetAllRecipientsRequestData`](../../doc/models/get-all-recipients-request-data.md) | Optional | - |

## Example (as JSON)

```json
{
  "identifier": {
    "accountIdentifier": "000026e2-0000-0000-0000-000000000000",
    "tokenName": "tokenName6"
  }
}
```

