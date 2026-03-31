
# Credit Builder Enroll Response Error Exception

Represents the response returned when enrolling in the Credit Builder program.
Contains a collection of purses associated with the enrollment.

*This model accepts additional fields of type object.*

## Structure

`CreditBuilderEnrollResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Purses` | [`List<Purse>`](../../doc/models/purse.md) | Optional | Gets or sets the array of purses associated with the Credit Builder enrollment. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "purses": [
    {
      "purseIdentifier": "purseIdentifier2",
      "purseType": "purseType0",
      "purseDescription": "purseDescription2",
      "availableBalance": 134.24,
      "ledgerBalance": 70.12
    },
    {
      "purseIdentifier": "purseIdentifier2",
      "purseType": "purseType0",
      "purseDescription": "purseDescription2",
      "availableBalance": 134.24,
      "ledgerBalance": 70.12
    },
    {
      "purseIdentifier": "purseIdentifier2",
      "purseType": "purseType0",
      "purseDescription": "purseDescription2",
      "availableBalance": 134.24,
      "ledgerBalance": 70.12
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
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

