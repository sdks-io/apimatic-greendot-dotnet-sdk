
# Create Amm Rule Response

Represents the response returned after creating an Automated Money Movement (AMM) rule.
Contains the unique enrollment key for the newly created AMM rule.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`CreateAmmRuleResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RuleEnrollmentKey` | `long?` | Optional | The unique enrollment key assigned to the newly created AMM rule.<br>Used to reference and manage the rule in subsequent operations. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "ruleEnrollmentKey": 232,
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

