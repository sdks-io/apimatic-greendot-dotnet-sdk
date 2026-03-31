
# Create Scan Capture Response Error Exception

Represents the response returned after processing a scan capture request for identity verification.
Contains the extracted document data, such as onboarding ID, document type, template type, and encrypted identity data.
Used to communicate the results of Matricula Consular ID image processing, enabling partners to complete onboarding and verification flows.

*This model accepts additional fields of type object.*

## Structure

`CreateScanCaptureResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DocumentData` | [`DocumentData`](../../doc/models/document-data.md) | Optional | Represents the extracted document data returned after a scan capture or identity verification operation.<br>Contains encrypted identity data, onboarding ID, document type, and template type.<br>Used to securely transmit identity information and document metadata for onboarding and compliance processes. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "documentData": {
    "encryptedIdentityData": {
      "version": "version0",
      "ephemeralPublicKey": "ephemeralPublicKey8",
      "publicKeyHash": "publicKeyHash4",
      "data": "data4"
    },
    "onboardingID": "onboardingID8",
    "documentType": "documentType4",
    "templateType": "templateType0"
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

