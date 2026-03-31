
# Get Atm Locations Response Error Exception

Represents the response returned after retrieving a list of ATM locations.
Contains a list of ATM locations, total record count, and paging information.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetAtmLocationsResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Locations` | [`List<AtmLocation>`](../../doc/models/atm-location.md) | Optional | The list of ATM locations matching the search or filter criteria. |
| `TotalRecordCount` | `int?` | Optional | The total number of ATM location records available for the query. |
| `Offset` | `int?` | Optional | The offset (starting index) for the current page of results. |
| `Limit` | `int?` | Optional | The maximum number of ATM locations returned in this response (page size). |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "locations": [
    {
      "name": "name8",
      "address": "address4",
      "city": "city8",
      "state": "state4",
      "zip": "zip2"
    },
    {
      "name": "name8",
      "address": "address4",
      "city": "city8",
      "state": "state4",
      "zip": "zip2"
    },
    {
      "name": "name8",
      "address": "address4",
      "city": "city8",
      "state": "state4",
      "zip": "zip2"
    }
  ],
  "totalRecordCount": 230,
  "offset": 238,
  "limit": 142,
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

