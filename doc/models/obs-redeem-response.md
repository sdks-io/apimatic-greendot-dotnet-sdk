
# Obs Redeem Response

Represents the response returned after a successful OBS (Online Banking Service) redemption operation.
Contains the account identifier and the redeemed amount.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`ObsRedeemResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier (UID or GUID) for the account associated with the redemption. |
| `RedeemedAmount` | `double?` | Optional | The amount that was redeemed in the OBS redemption operation. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier0",
  "redeemedAmount": 136.44,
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
    }
  ]
}
```

