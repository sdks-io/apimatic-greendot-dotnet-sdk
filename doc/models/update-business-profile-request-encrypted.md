
# Update Business Profile Request Encrypted

Represents a request to update a business profile using encrypted business profile data.
Inherits all properties from Gd.Bos.DataTransfer.Request.UpdateBusinessProfileRequest.

## Structure

`UpdateBusinessProfileRequestEncrypted`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EncryptedBusinessProfile` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `BusinessProfile` | [`BusinessProfile`](../../doc/models/business-profile.md) | Optional | Represents a business profile entity used for updating business account information.<br>Contains business identity, address, contact, and industry details. |
| `BusinessData` | [`BusinessProfile`](../../doc/models/business-profile.md) | Optional | Represents a business profile entity used for updating business account information.<br>Contains business identity, address, contact, and industry details. |

## Example (as JSON)

```json
{
  "encryptedBusinessProfile": {
    "version": "version8",
    "ephemeralPublicKey": "ephemeralPublicKey0",
    "publicKeyHash": "publicKeyHash6",
    "data": "data2"
  },
  "businessProfile": {
    "businessType": "businessType4",
    "businessName": "businessName4",
    "businessLegalName": "businessLegalName0",
    "businessEmbossedName": "businessEmbossedName4",
    "businessAddressLine1": "businessAddressLine12"
  },
  "businessData": {
    "businessType": "businessType4",
    "businessName": "businessName4",
    "businessLegalName": "businessLegalName0",
    "businessEmbossedName": "businessEmbossedName4",
    "businessAddressLine1": "businessAddressLine12"
  }
}
```

