
# Create Kyc 2 Response Error Exception

Represents the response returned after creating a KYC2 gate request.
Contains the KYC2 gate details, including pending gate, status, attempts remaining, required properties, identity challenges, and encrypted challenge data.
Used to communicate the next required verification step, current KYC progress, and any additional identity challenge questions for the user.

*This model accepts additional fields of type object.*

## Structure

`CreateKyc2ResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `KycGate` | [`CreateKyc2`](../../doc/models/create-kyc-2.md) | Optional | Represents the KYC2 gate details returned after a KYC2 request.<br>Contains pending KYC gate, status, attempts remaining, required properties, identity challenges, and encrypted challenge data.<br>Used to communicate the next required verification step, current KYC progress, and any additional identity challenge questions for the user. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "kycGate": {
    "pendingKycGate": "pendingKycGate2",
    "kycGateAttemptsRemaining": 160,
    "kycGateStatus": "kycGateStatus0",
    "requiredProperties": [
      "requiredProperties4",
      "requiredProperties5"
    ],
    "identityChallenges": [
      {
        "questionId": 164,
        "questionText": "questionText8",
        "identityChallengeAnswerChoices": [
          {
            "answerId": 16,
            "content": "content6"
          },
          {
            "answerId": 16,
            "content": "content6"
          },
          {
            "answerId": 16,
            "content": "content6"
          }
        ]
      }
    ]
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

