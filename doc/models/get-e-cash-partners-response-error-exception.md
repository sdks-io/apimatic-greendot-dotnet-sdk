
# Get E Cash Partners Response Error Exception

Get ECash Partners Response – Contains the list of eCash partners (retailers) for a specific account.

*This model accepts additional fields of type object.*

## Structure

`GetECashPartnersResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Partners` | [`List<Partner>`](../../doc/models/partner.md) | Optional | The list of eCash partners (retailers). |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "partners": [
    {
      "partnerId": "partnerId0",
      "partnerName": "partnerName4",
      "faceFee": "faceFee4"
    },
    {
      "partnerId": "partnerId0",
      "partnerName": "partnerName4",
      "faceFee": "faceFee4"
    },
    {
      "partnerId": "partnerId0",
      "partnerName": "partnerName4",
      "faceFee": "faceFee4"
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

