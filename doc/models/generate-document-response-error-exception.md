
# Generate Document Response Error Exception

Represents the response returned after generating a DocV document request for Socure DocV SDK initialization.
Contains the reference ID, document upload URL, and DocVTransaction token required for document upload and verification.
Used to provide partners with the necessary information to upload user identity documents and initialize the verification process.

*This model accepts additional fields of type object.*

## Structure

`GenerateDocumentResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ReferenceId` | `string` | Optional | The unique reference identifier for the document request.<br>Used to track and correlate the document upload and verification process. |
| `DocumentUploadUrl` | `string` | Optional | The URL to which the user’s identity document should be uploaded.<br>Used by partners to submit document images for verification. |
| `DocVTransactionToken` | `string` | Optional | The DocVTransaction token generated for the document verification session.<br>Used to initialize the Socure DocV SDK and link the uploaded document to the verification flow. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "referenceId": "referenceId0",
  "documentUploadUrl": "documentUploadUrl2",
  "docVTransactionToken": "docVTransactionToken6",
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

