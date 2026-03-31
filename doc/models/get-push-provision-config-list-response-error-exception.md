
# Get Push Provision Config List Response Error Exception

Represents the response containing a list of push provisioning configuration objects.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetPushProvisionConfigListResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProvisionConfigs` | [`List<ProvisionConfig>`](../../doc/models/provision-config.md) | Optional | Gets or sets the array of push provisioning configuration objects.<br>Each Gd.Bos.DataTransfer.ProvisionConfig contains wallet provider, encryption version, and payment network operator information. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "provisionConfigs": [
    {
      "walletProvider": "Samsung",
      "tokenServiceProviderEncryptionVersion": "tokenServiceProviderEncryptionVersion8",
      "paymentNetworkOperator": "paymentNetworkOperator2"
    },
    {
      "walletProvider": "Samsung",
      "tokenServiceProviderEncryptionVersion": "tokenServiceProviderEncryptionVersion8",
      "paymentNetworkOperator": "paymentNetworkOperator2"
    },
    {
      "walletProvider": "Samsung",
      "tokenServiceProviderEncryptionVersion": "tokenServiceProviderEncryptionVersion8",
      "paymentNetworkOperator": "paymentNetworkOperator2"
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

