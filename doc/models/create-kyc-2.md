
# Create Kyc 2

Represents the KYC2 gate details returned after a KYC2 request.
Contains pending KYC gate, status, attempts remaining, required properties, identity challenges, and encrypted challenge data.
Used to communicate the next required verification step, current KYC progress, and any additional identity challenge questions for the user.

## Structure

`CreateKyc2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PendingKycGate` | `string` | Optional | The pending KYC gate value indicating the next verification step required for the user. |
| `KycGateAttemptsRemaining` | `int?` | Optional | The number of KYC gate attempts remaining for the user.<br>Used to track how many more attempts are allowed for the current KYC gate. |
| `KycGateStatus` | `string` | Optional | The status of the current KYC gate (e.g., "Pending", "Passed", "Failed"). |
| `RequiredProperties` | `List<string>` | Optional | The list of required properties for the KYC2 gate, such as additional fields or documents needed. |
| `IdentityChallenges` | [`List<IdentityChallenge>`](../../doc/models/identity-challenge.md) | Optional | The list of identity challenge questions presented to the user for verification.<br>Each challenge includes a question, possible answer choices, and metadata. |
| `EncryptedIdentityChallenges` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |

## Example (as JSON)

```json
{
  "pendingKycGate": "pendingKycGate4",
  "kycGateAttemptsRemaining": 34,
  "kycGateStatus": "kycGateStatus8",
  "requiredProperties": [
    "requiredProperties6",
    "requiredProperties7"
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
}
```

