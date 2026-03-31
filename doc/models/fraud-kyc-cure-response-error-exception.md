
# Fraud Kyc Cure Response Error Exception

Represents the response for a fraud or KYC (Know Your Customer) cure operation.

*This model accepts additional fields of type object.*

## Structure

`FraudKycCureResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `KycGate` | [`KycGate`](../../doc/models/kyc-gate.md) | Optional | Represents a Know Your Customer (KYC) gate, containing the current KYC state data for a user or account. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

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

