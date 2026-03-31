
# Get Tokenized Url Request

Represents a request to generate or retrieve a tokenized URL for a dispute or customer action.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`GetTokenizedUrlRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CaseType` | `string` | Optional | The type of case for which the tokenized URL is being requested (e.g., "dispute", "inquiry"). |
| `AccessToken` | `string` | Optional | The access token used for authentication or authorization. |
| `QfdChannel` | `string` | Optional | The channel through which the request is made (e.g., "web", "mobile", "api"). |

## Example (as JSON)

```json
{
  "caseType": "caseType8",
  "accessToken": "accessToken0",
  "qfdChannel": "qfdChannel6"
}
```

