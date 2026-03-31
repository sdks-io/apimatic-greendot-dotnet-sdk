
# Get Replacement Card Response Error Exception

Get Replacement Card Response – Contains the list of available card options for a specific account.
Used to provide card option details such as type, description, and eligibility.

*This model accepts additional fields of type object.*

## Structure

`GetReplacementCardResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Options` | [`List<CardOption>`](../../doc/models/card-option.md) | Optional | The list of available card options for the account.<br>Each item contains details about a card option that can be issued as a replacement. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "options": [
    {
      "cardType": "cardType6",
      "fee": 190.74,
      "isFreeEligible": false
    }
  ],
  "responseDetails": [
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

