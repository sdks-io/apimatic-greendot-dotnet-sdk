
# Partner by Location Data

Partner By Location Data – Represents information about an eCash partner (retailer) found by location search.
Used to provide partner and retailer details, including identifiers, names, face fee, retailer code, and display priority in location-based partner search responses.

## Structure

`PartnerByLocationData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PartnerId` | `string` | Optional | The unique identifier of the eCash partner (retailer). |
| `PartnerName` | `string` | Optional | The display name of the eCash partner (retailer). |
| `FaceFee` | `string` | Optional | The face fee (as a string, e.g., "3.95") associated with transactions at this partner location. |
| `RetailerCode` | `string` | Optional | The unique code assigned to the retailer location. |
| `RetailerName` | `string` | Optional | The display name of the retailer location. |
| `RetailerDisplayPriority` | `int?` | Optional | The display priority for the retailer in search results (lower values indicate higher priority). |

## Example (as JSON)

```json
{
  "partnerId": "partnerId2",
  "partnerName": "partnerName6",
  "faceFee": "faceFee6",
  "retailerCode": "retailerCode2",
  "retailerName": "retailerName2"
}
```

