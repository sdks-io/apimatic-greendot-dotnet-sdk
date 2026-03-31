
# Get Consumer Profile Extension Response Error Exception

Get Consumer Profile Extension Response – Returns the requested extension attributes for a consumer profile.
Used to provide additional profile information such as MLA status, SCRA status, prospect data, verification dates, and compliance attributes.

*This model accepts additional fields of type object.*

## Structure

`GetConsumerProfileExtensionResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ConsumerProfileExtension` | [`List<ConsumerProfileExtension>`](../../doc/models/consumer-profile-extension.md) | Optional | A list of consumer profile extension attributes and their values for the specified profile.<br>Each item contains the attribute type (see !:ConsumerProfileExtensionAttribute) and its corresponding value. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "consumerProfileExtension": [
    {
      "consumerProfileExtensionAttribute": "FrozenDataOfCLI",
      "consumerProfileExtensionAttributeValue": "consumerProfileExtensionAttributeValue8"
    },
    {
      "consumerProfileExtensionAttribute": "FrozenDataOfCLI",
      "consumerProfileExtensionAttributeValue": "consumerProfileExtensionAttributeValue8"
    },
    {
      "consumerProfileExtensionAttribute": "FrozenDataOfCLI",
      "consumerProfileExtensionAttributeValue": "consumerProfileExtensionAttributeValue8"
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

