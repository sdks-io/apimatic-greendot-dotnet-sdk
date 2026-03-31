
# Generate Verifications Response

Represents the response for generating contact verifications.
Contains the identifier for the contact verification and standard response metadata.

## Structure

`GenerateVerificationsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ContactVerificationIdentifier` | `string` | Optional | Gets or sets the unique identifier for the contact verification.<br>Used to track and reference the verification process for a contact. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "contactVerificationIdentifier": "contactVerificationIdentifier4",
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ]
}
```

