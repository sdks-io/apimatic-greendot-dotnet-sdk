
# Add Interest Rate Tier Response Error Exception

*This model accepts additional fields of type object.*

## Structure

`AddInterestRateTierResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `InterestRateTierIdentifier` | `string` | Optional | - |
| `InterestYieldStartDate` | `string` | Optional | - |
| `Apy` | `string` | Optional | - |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "interestRateTierIdentifier": "interestRateTierIdentifier8",
  "interestYieldStartDate": "interestYieldStartDate0",
  "apy": "apy8",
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

