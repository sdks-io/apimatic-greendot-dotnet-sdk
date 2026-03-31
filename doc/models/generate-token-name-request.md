
# Generate Token Name Request

Represents a request to generate token name suggestions.
Contains user details and context for generating token names.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`GenerateTokenNameRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Firstname` | `string` | Optional | The first name of the user for whom token names are being generated. |
| `Lastname` | `string` | Optional | The last name of the user for whom token names are being generated. |
| `Externalresource` | `string` | Optional | An external resource identifier or context used for token name generation. |

## Example (as JSON)

```json
{
  "firstname": "firstname8",
  "lastname": "lastname6",
  "externalresource": "externalresource6"
}
```

