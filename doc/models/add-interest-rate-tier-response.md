
# Add Interest Rate Tier Response

## Structure

`AddInterestRateTierResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `InterestRateTierIdentifier` | `string` | Optional | - |
| `InterestYieldStartDate` | `string` | Optional | - |
| `Apy` | `string` | Optional | - |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "interestRateTierIdentifier": "interestRateTierIdentifier6",
  "interestYieldStartDate": "interestYieldStartDate2",
  "apy": "apy0",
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
  ]
}
```

