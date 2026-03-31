
# Get Check Images Response Error Exception

Represents the response containing check image data for a check deposit or retrieval operation.

*This model accepts additional fields of type object.*

## Structure

`GetCheckImagesResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EncryptedCheckImageData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `CheckImageData` | [`CheckImage`](../../doc/models/check-image.md) | Optional | Represents the front and back images of a check. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "encryptedCheckImageData": {
    "version": "version0",
    "ephemeralPublicKey": "ephemeralPublicKey8",
    "publicKeyHash": "publicKeyHash4",
    "data": "data4"
  },
  "checkImageData": {
    "frontCheckImage": "frontCheckImage4",
    "backCheckImage": "backCheckImage4"
  },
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

