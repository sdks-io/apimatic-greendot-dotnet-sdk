
# Create Kyc 1 Response Error Exception

Represents the response returned after creating a KYC1 gate request.
Contains the KYC1 gate details, including pending gate, status, and any required properties for further verification.
Used to communicate the next required verification step and current KYC progress for the user.

*This model accepts additional fields of type object.*

## Structure

`CreateKyc1ResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `KycGate` | [`CreateKyc1`](../../doc/models/create-kyc-1.md) | Optional | Represents the KYC1 gate details returned after a KYC1 request.<br>Contains the pending KYC gate, its status, and any required properties for further verification.<br>Used to communicate the next required verification step and current KYC progress for the user. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "kycGate": {
    "pendingKycGate": "pendingKycGate2",
    "kycGateStatus": "kycGateStatus0",
    "requiredProperties": [
      "requiredProperties4",
      "requiredProperties5"
    ]
  },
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

