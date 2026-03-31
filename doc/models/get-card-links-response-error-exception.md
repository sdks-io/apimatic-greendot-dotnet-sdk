
# Get Card Links Response Error Exception

Get Card Links Response – Represents the response containing lists of card and bank links associated with a customer profile.
Provides detailed information for each linked card and bank, including identifiers, cardholder/bankholder information, account details, and link status.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetCardLinksResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CardInformation` | [`List<ProfileInformation>`](../../doc/models/profile-information.md) | Optional | List of linked card profiles for the customer.<br>Each Gd.Bos.DataTransfer.Response.ProfileInformation contains cardholder and card details. |
| `BankInformation` | [`List<BankProfileInformation>`](../../doc/models/bank-profile-information.md) | Optional | List of linked bank profiles for the customer.<br>Each Gd.Bos.DataTransfer.Response.BankProfileInformation contains bank account and holder details. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "cardInformation": [
    {
      "bankName": "bankName8",
      "firstName": "firstName2",
      "lastName": "lastName6",
      "nickName": "nickName8",
      "zipCode": "zipCode4"
    }
  ],
  "bankInformation": [
    {
      "paymentInstrumentType": "paymentInstrumentType8",
      "abaRoutingNumber": "abaRoutingNumber8",
      "bankAccountNumber": "bankAccountNumber6",
      "bankAccountType": "bankAccountType0",
      "bankName": "bankName2"
    },
    {
      "paymentInstrumentType": "paymentInstrumentType8",
      "abaRoutingNumber": "abaRoutingNumber8",
      "bankAccountNumber": "bankAccountNumber6",
      "bankAccountType": "bankAccountType0",
      "bankName": "bankName2"
    },
    {
      "paymentInstrumentType": "paymentInstrumentType8",
      "abaRoutingNumber": "abaRoutingNumber8",
      "bankAccountNumber": "bankAccountNumber6",
      "bankAccountType": "bankAccountType0",
      "bankName": "bankName2"
    }
  ],
  "responseDetails": [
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

