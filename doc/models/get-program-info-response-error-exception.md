
# Get Program Info Response Error Exception

Represents the response containing program information, including program code, name, description, and brand name.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetProgramInfoResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProgramCode` | `string` | Optional | Gets or sets the unique code identifying the program. |
| `ProgramName` | `string` | Optional | Gets or sets the name of the program. |
| `ProgramDescription` | `string` | Optional | Gets or sets the description of the program. |
| `BrandName` | `string` | Optional | Gets or sets the name of the brand associated with the program. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "programCode": "programCode6",
  "programName": "programName2",
  "programDescription": "programDescription4",
  "brandName": "brandName2",
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

