
# Get Validate Ssn Response Error Exception

Represents the response returned after validating or retrieving a user's Social Security Number (SSN) association for an account.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.
Contains a flag indicating whether the SSN matched and the number of mismatches encountered.
Used to communicate the result of SSN validation for compliance, onboarding, or identity verification processes.

*This model accepts additional fields of type object.*

## Structure

`GetValidateSsnResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SsnIsMatched` | `bool?` | Optional | Indicates whether the provided SSN matches the expected value for the user. |
| `MismatchCount` | `int?` | Optional | The number of times the provided SSN did not match the expected value for the user. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "ssnIsMatched": false,
  "mismatchCount": 230,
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

