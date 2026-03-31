
# Get Business Lookup Response Error Exception

Represents the response returned after retrieving business lookup data.
Contains lists of available business industries, consumer profile types, and consumer profile roles.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetBusinessLookupResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BusinessIndustry` | [`List<IndustryItem>`](../../doc/models/industry-item.md) | Optional | The list of available business industries, each with a code and description. |
| `ConsumerProfileType` | [`List<StructureItem>`](../../doc/models/structure-item.md) | Optional | The list of available consumer profile types (business structures), each with a code, description, and allowed number of owners. |
| `ConsumerProfileRole` | [`List<RoleItem>`](../../doc/models/role-item.md) | Optional | The list of available consumer profile roles, each with a code, description, and associated profile type codes. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "businessIndustry": [
    {
      "businessIndustryCode": "businessIndustryCode2",
      "description": "description2"
    }
  ],
  "consumerProfileType": [
    {
      "consumerProfileTypeCode": "consumerProfileTypeCode2",
      "description": "description4",
      "numberOfOwnersAllowed": 10
    }
  ],
  "consumerProfileRole": [
    {
      "consumerProfileRoleCode": "consumerProfileRoleCode4",
      "description": "description0",
      "consumerProfileTypeCodes": [
        "consumerProfileTypeCodes6",
        "consumerProfileTypeCodes5"
      ]
    },
    {
      "consumerProfileRoleCode": "consumerProfileRoleCode4",
      "description": "description0",
      "consumerProfileTypeCodes": [
        "consumerProfileTypeCodes6",
        "consumerProfileTypeCodes5"
      ]
    },
    {
      "consumerProfileRoleCode": "consumerProfileRoleCode4",
      "description": "description0",
      "consumerProfileTypeCodes": [
        "consumerProfileTypeCodes6",
        "consumerProfileTypeCodes5"
      ]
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

