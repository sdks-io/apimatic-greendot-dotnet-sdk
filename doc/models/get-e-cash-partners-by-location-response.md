
# Get E Cash Partners by Location Response

Get ECash Partners By Location Response – Contains the list of eCash partners (retailers) found by location.

## Structure

`GetECashPartnersByLocationResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Partners` | [`List<PartnerByLocationData>`](../../doc/models/partner-by-location-data.md) | Optional | The list of eCash partners (retailers) found by location. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "partners": [
    {
      "partnerId": "partnerId0",
      "partnerName": "partnerName4",
      "faceFee": "faceFee4",
      "retailerCode": "retailerCode0",
      "retailerName": "retailerName4"
    },
    {
      "partnerId": "partnerId0",
      "partnerName": "partnerName4",
      "faceFee": "faceFee4",
      "retailerCode": "retailerCode0",
      "retailerName": "retailerName4"
    }
  ],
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

