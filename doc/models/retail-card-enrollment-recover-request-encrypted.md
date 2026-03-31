
# Retail Card Enrollment Recover Request Encrypted

Represents a request to recover a retail card enrollment using encrypted user data.
Inherits all properties from Gd.Bos.DataTransfer.Request.RetailCardEnrollmentRecoverRequest.

## Structure

`RetailCardEnrollmentRecoverRequestEncrypted`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `UserData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `AccountIdentifier` | `string` | Required | The unique identifier (UID or GUID) for the account associated with the retail card enrollment recovery.<br><br>**Constraints**: *Minimum Length*: `1` |
| `FraudData` | `object` | Optional | Optional. Additional fraud-related data as key-value pairs for further analysis or processing. |
| `RequestTempCardOnly` | `bool?` | Optional | Indicates whether the recovery request is for a temporary card only. |

## Example (as JSON)

```json
{
  "userData": {
    "version": "version4",
    "ephemeralPublicKey": "ephemeralPublicKey4",
    "publicKeyHash": "publicKeyHash0",
    "data": "data8"
  },
  "accountIdentifier": "accountIdentifier8",
  "fraudData": {
    "key0": {
      "key1": "val1",
      "key2": "val2"
    },
    "key1": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "requestTempCardOnly": false
}
```

