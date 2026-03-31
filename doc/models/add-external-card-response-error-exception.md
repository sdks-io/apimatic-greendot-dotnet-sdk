
# Add External Card Response Error Exception

Represents the response returned after adding an external card to a customer profile.
Contains details about the card, its network, eligibility for funding and withdrawal, and a unique identifier for the external card.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`AddExternalCardResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BankName` | `string` | Optional | The name of the bank that issued the external card. |
| `Network` | `string` | Optional | The payment network associated with the card (e.g., Visa, Mastercard). |
| `FundingEligible` | `bool?` | Optional | Indicates whether the card is eligible for funding (can receive deposits). |
| `WithdrawalEligible` | `bool?` | Optional | Indicates whether the card is eligible for withdrawal (can be used for cash-out). |
| `AccountExternalCardIdentifier` | `Guid?` | Optional | Unique identifier for the external card account, used for future operations. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "bankName": "bankName0",
  "network": "network0",
  "fundingEligible": false,
  "withdrawalEligible": false,
  "accountExternalCardIdentifier": "0000162e-0000-0000-0000-000000000000",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

