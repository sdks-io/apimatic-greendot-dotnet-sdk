
# Get Validate Identity Response Error Exception

Get Validate Identity Response – Returns the result of a user identity validation operation.
Indicates whether the provided identity information matches the records and provides the count of mismatched fields.
Used for KYC, onboarding, and compliance verification workflows.

*This model accepts additional fields of type object.*

## Structure

`GetValidateIdentityResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IdentityIsMatched` | `bool?` | Optional | Indicates whether the provided identity information matches the user's records.<br>`true` if all identity fields match; `false` if there are mismatches. |
| `MismatchCount` | `int?` | Optional | The number of fields that did not match during identity validation.<br>A value of 0 indicates a complete match; any positive value indicates the count of mismatched fields. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "identityIsMatched": false,
  "mismatchCount": 120,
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

