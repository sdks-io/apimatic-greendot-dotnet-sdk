
# Get Business Profile Response Error Exception

Represents the response returned after retrieving a business profile for an account.
Contains both the plain and encrypted business profile data.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetBusinessProfileResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BusinessProfile` | [`BusinessProfile`](../../doc/models/business-profile.md) | Optional | Represents a business profile entity used for updating business account information.<br>Contains business identity, address, contact, and industry details. |
| `EncryptedBusinessProfile` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "businessProfile": {
    "businessType": "businessType4",
    "businessName": "businessName4",
    "businessLegalName": "businessLegalName0",
    "businessEmbossedName": "businessEmbossedName4",
    "businessAddressLine1": "businessAddressLine12"
  },
  "encryptedBusinessProfile": {
    "version": "version8",
    "ephemeralPublicKey": "ephemeralPublicKey0",
    "publicKeyHash": "publicKeyHash6",
    "data": "data2"
  },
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

