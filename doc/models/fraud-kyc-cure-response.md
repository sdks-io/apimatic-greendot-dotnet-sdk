
# Fraud Kyc Cure Response

Represents the response for a fraud or KYC (Know Your Customer) cure operation.

## Structure

`FraudKycCureResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `KycGate` | [`KycGate`](../../doc/models/kyc-gate.md) | Optional | Represents a Know Your Customer (KYC) gate, containing the current KYC state data for a user or account. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "kycGate": {
    "kycStateData": {
      "ofacStatus": "ofacStatus6",
      "kycStatus": "kycStatus2",
      "kycPendingGate": "kycPendingGate0"
    }
  },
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

