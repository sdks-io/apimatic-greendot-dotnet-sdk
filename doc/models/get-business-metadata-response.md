
# Get Business Metadata Response

Represents the response returned after retrieving business metadata for an account.
Contains business information, address, and a list of owners.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`GetBusinessMetadataResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Info` | [`BusinessInfoDataModel`](../../doc/models/business-info-data-model.md) | Optional | Represents business information details for a business account. |
| `Address` | [`BusinessAddressDataModel`](../../doc/models/business-address-data-model.md) | Optional | Represents the business address details for a business account. |
| `Owners` | [`List<GetOwnerDataTransferModel>`](../../doc/models/get-owner-data-transfer-model.md) | Optional | The list of owners associated with the business, including identifiers, names, address, SSN, birth year, and verification status. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "info": {
    "businessName": "businessName8",
    "businessIndustryCode": "businessIndustryCode4",
    "incorporatedState": "incorporatedState4",
    "startDate": "startDate0",
    "last4TaxId": "last4TaxId0"
  },
  "address": {
    "addressLineone": "addressLineone6",
    "addressLinetwo": "addressLinetwo0",
    "city": "city6",
    "state": "state2",
    "zip": "zip0"
  },
  "owners": [
    {
      "ownerIdentifier": "ownerIdentifier8",
      "firstName": "firstName0",
      "middleName": "middleName2",
      "lastName": "lastName8",
      "addresslineone": "addresslineone2"
    },
    {
      "ownerIdentifier": "ownerIdentifier8",
      "firstName": "firstName0",
      "middleName": "middleName2",
      "lastName": "lastName8",
      "addresslineone": "addresslineone2"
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
  ]
}
```

