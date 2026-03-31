
# Consumer Profile Extension

Consumer Profile Extension – Represents a single extension attribute and its value for a consumer profile.
Used to provide additional profile information such as MLA status, SCRA status, prospect data, verification dates, and compliance attributes.

## Structure

`ConsumerProfileExtension`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ConsumerProfileExtensionAttribute` | [`ConsumerProfileExtensionAttribute?`](../../doc/models/consumer-profile-extension-attribute.md) | Optional | The type of extension attribute for the consumer profile.<br>Value is a member of Gd.Bos.DataTransfer.ConsumerProfileExtension.ConsumerProfileExtensionAttribute, such as MLAStatus, SCRAStatus, ProspectProfile, etc. |
| `ConsumerProfileExtensionAttributeValue` | `string` | Optional | The value of the extension attribute for the consumer profile.<br>The format and meaning depend on the attribute type (e.g., status, date, identifier, boolean). |

## Example (as JSON)

```json
{
  "consumerProfileExtensionAttribute": "ProspectProfile",
  "consumerProfileExtensionAttributeValue": "consumerProfileExtensionAttributeValue2"
}
```

