
# Get Enrollment Type by Mapping Identifier Response Error Exception

Represents the response returned when retrieving the enrollment type associated with a specific mapping identifier.
Contains the mapping identifier and the corresponding enrollment type.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetEnrollmentTypeByMappingIdentifierResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MappingIdentifier` | `string` | Optional | The unique mapping identifier used to look up the enrollment type. |
| `EnrollmentType` | `string` | Optional | The enrollment type associated with the specified mapping identifier (e.g., "Retail", "SCC", "Samples"). |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "mappingIdentifier": "mappingIdentifier6",
  "enrollmentType": "enrollmentType6",
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    },
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    },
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

