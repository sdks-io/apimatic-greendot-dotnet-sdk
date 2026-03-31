
# Validate Identity Response Error Exception

Represents the response returned after validating a user's identity information.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.
Contains the mismatch count, indicating the number of times the provided identity information did not match the expected value for the user.
Used to communicate the result of identity validation as part of KYC (Know Your Customer) or onboarding processes.

*This model accepts additional fields of type object.*

## Structure

`ValidateIdentityResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MismatchCount` | `int?` | Optional | The number of times the provided identity information did not match the expected value for the user. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "mismatchCount": 156,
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

