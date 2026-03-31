
# Get Fee Waivers Request

Represents a request to retrieve fee waivers for a specific account within a date range.
Contains account identifier and required start/end dates for the query.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`GetFeeWaiversRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `StartDate` | `string` | Required | The start date (inclusive) for the fee waiver query, formatted as a string (e.g., "yyyy-MM-dd"). |
| `EndDate` | `string` | Required | The end date (inclusive) for the fee waiver query, formatted as a string (e.g., "yyyy-MM-dd"). |

## Example (as JSON)

```json
{
  "startDate": "startDate4",
  "endDate": "endDate6"
}
```

