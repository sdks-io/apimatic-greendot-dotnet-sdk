
# Update Amm Rule Response Error Exception

Represents the response returned after updating an Automated Money Movement (AMM) rule.
Contains the updated AMM rule details.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`UpdateAmmRuleResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `UpdatedRule` | [`AmmRule`](../../doc/models/amm-rule.md) | Optional | Represents an Automated Money Movement (AMM) rule configuration.<br>Contains identifiers, scheduling, transfer details, merchant categories, and associated transactions.<br>Used to define, manage, and execute automated money movement rules for accounts. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "updatedRule": {
    "ruleID": 172,
    "accountID": "00000f2c-0000-0000-0000-000000000000",
    "ruleType": "ruleType8",
    "ruleFrequency": "ruleFrequency8",
    "ammRuleName": "ammRuleName6"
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

