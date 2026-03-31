
# Get All External Cards Response Error Exception

Get All External Cards Response – Represents the response containing a list of external payment cards associated with a customer account.
Provides the maximum number of cards allowed and a collection of external card details, including identifiers, cardholder information, eligibility, and masked card data.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase, including response details and status.

*This model accepts additional fields of type object.*

## Structure

`GetAllExternalCardsResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ExternalCards` | [`List<ExternalCard>`](../../doc/models/external-card.md) | Optional | The list of external cards associated with the account.<br>Each Gd.Bos.DataTransfer.ExternalCard contains details such as identifiers, expiration, network, cardholder, address, eligibility, and masked PAN. |
| `MaxCardsAllowed` | `int?` | Optional | The maximum number of external cards allowed for the account. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "externalCards": [
    {
      "accountExternalPaymentIdentifier": "000018cc-0000-0000-0000-000000000000",
      "expirationDate": {
        "version": "version0",
        "ephemeralPublicKey": "ephemeralPublicKey2",
        "publicKeyHash": "publicKeyHash6",
        "data": "data4"
      },
      "network": "network8",
      "bankName": "bankName8",
      "nickName": "nickName8"
    },
    {
      "accountExternalPaymentIdentifier": "000018cc-0000-0000-0000-000000000000",
      "expirationDate": {
        "version": "version0",
        "ephemeralPublicKey": "ephemeralPublicKey2",
        "publicKeyHash": "publicKeyHash6",
        "data": "data4"
      },
      "network": "network8",
      "bankName": "bankName8",
      "nickName": "nickName8"
    },
    {
      "accountExternalPaymentIdentifier": "000018cc-0000-0000-0000-000000000000",
      "expirationDate": {
        "version": "version0",
        "ephemeralPublicKey": "ephemeralPublicKey2",
        "publicKeyHash": "publicKeyHash6",
        "data": "data4"
      },
      "network": "network8",
      "bankName": "bankName8",
      "nickName": "nickName8"
    }
  ],
  "maxCardsAllowed": 144,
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

