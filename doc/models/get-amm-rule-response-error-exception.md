
# Get Amm Rule Response Error Exception

Represents the response returned after retrieving Automated Money Movement (AMM) rules for an account.
Contains a list of AMM rule configurations.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetAmmRuleResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Rules` | [`List<AmmRule>`](../../doc/models/amm-rule.md) | Optional | The list of Automated Money Movement (AMM) rules for the account.<br>Each Gd.Bos.DataTransfer.AMMRule includes rule identifiers, configuration, scheduling, transfer details, merchant categories, and associated transactions. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "rules": [
    {
      "ruleID": 88,
      "accountID": "00002660-0000-0000-0000-000000000000",
      "ruleType": "ruleType6",
      "ruleFrequency": "ruleFrequency0",
      "ammRuleName": "ammRuleName2"
    }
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

