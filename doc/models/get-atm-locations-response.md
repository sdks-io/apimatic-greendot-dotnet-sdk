
# Get Atm Locations Response

Represents the response returned after retrieving a list of ATM locations.
Contains a list of ATM locations, total record count, and paging information.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`GetAtmLocationsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Locations` | [`List<AtmLocation>`](../../doc/models/atm-location.md) | Optional | The list of ATM locations matching the search or filter criteria. |
| `TotalRecordCount` | `int?` | Optional | The total number of ATM location records available for the query. |
| `Offset` | `int?` | Optional | The offset (starting index) for the current page of results. |
| `Limit` | `int?` | Optional | The maximum number of ATM locations returned in this response (page size). |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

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
    }
  ],
  "totalRecordCount": 8,
  "offset": 220,
  "limit": 124,
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ]
}
```

