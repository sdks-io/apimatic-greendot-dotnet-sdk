
# Get Pmt List Response Error Exception

Represents the response returned after retrieving the list of product material types (PMT) for a program.
Contains a list of product material type entries, each describing a program code, material type, and default status.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetPmtListResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Productmaterialtypes` | [`List<Pmt>`](../../doc/models/pmt.md) | Optional | The list of product material types available for the program.<br>Each entry contains the program code, product material type, and whether it is the default. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "productmaterialtypes": [
    {
      "programcode": "programcode4",
      "productmaterialtype": "productmaterialtype4",
      "isdefault": false
    },
    {
      "programcode": "programcode4",
      "productmaterialtype": "productmaterialtype4",
      "isdefault": false
    }
  ],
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

