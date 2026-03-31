
# Create Mrdc Assessment Response Error Exception

Represents the response returned after assessing a Mobile Remote Deposit Capture (MRDC) transfer request.
Contains information about account holders involved in the assessment and any unmet prerequisites required for MRDC eligibility.

*This model accepts additional fields of type object.*

## Structure

`CreateMrdcAssessmentResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountHolders` | [`List<AccountHolderAssess>`](../../doc/models/account-holder-assess.md) | Optional | A list of account holders associated with the MRDC transfer assessment.<br>Each account holder includes identifiers and KYC (Know Your Customer) gate status information. |
| `Prerequisites` | `List<string>` | Optional | A list of prerequisite conditions that must be met before the MRDC transfer can proceed.<br>If any prerequisites are returned, the customer must fulfill them to be eligible for MRDC check deposit. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "accountHolders": [
    {
      "accountIdentifier": "accountIdentifier4",
      "userIdentifier": "userIdentifier4",
      "pendingkycGate": "pendingkycGate4"
    },
    {
      "accountIdentifier": "accountIdentifier4",
      "userIdentifier": "userIdentifier4",
      "pendingkycGate": "pendingkycGate4"
    }
  ],
  "prerequisites": [
    "prerequisites1",
    "prerequisites0"
  ],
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

