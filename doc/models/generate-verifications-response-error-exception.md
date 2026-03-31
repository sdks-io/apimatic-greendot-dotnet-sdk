
# Generate Verifications Response Error Exception

Represents the response for generating contact verifications.
Contains the identifier for the contact verification and standard response metadata.

*This model accepts additional fields of type object.*

## Structure

`GenerateVerificationsResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ContactVerificationIdentifier` | `string` | Optional | Gets or sets the unique identifier for the contact verification.<br>Used to track and reference the verification process for a contact. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "contactVerificationIdentifier": "contactVerificationIdentifier8",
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

