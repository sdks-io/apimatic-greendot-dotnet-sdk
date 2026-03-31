
# Create Idv Response Error Exception

Represents the response returned after submitting identification verification information.
Contains KYC state data.

*This model accepts additional fields of type object.*

## Structure

`CreateIdvResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `KycGate` | [`CreateIdv`](../../doc/models/create-idv.md) | Optional | Represents the response object for an IDV (Identity Verification) operation.<br>Contains the KYC (Know Your Customer) state data, including OFAC screening status, overall KYC status, and any pending KYC gates.<br>Used to communicate the current verification and compliance state for a user after an IDV request. |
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

