
# Response Detail Error Exception

Represents a detailed status or error message for an API response.
Contains a code, optional subcode, human-readable description, and a URL for more information.
Used to provide granular feedback about the outcome of an operation, including success, warnings, or errors.

*This model accepts additional fields of type object.*

## Structure

`ResponseDetailErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `int?` | Optional | The primary status or error code for the response (e.g., 200 for success, 400 for validation error). |
| `SubCode` | `int?` | Optional | An optional subcode providing more granular detail about the response or error. |
| `Description` | `string` | Optional | A human-readable description of the response, error, or status. |
| `Url` | `string` | Optional | A URL linking to documentation or a web page with more information about the response code. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "code": 246,
  "subCode": 48,
  "description": "description2",
  "url": "url6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

