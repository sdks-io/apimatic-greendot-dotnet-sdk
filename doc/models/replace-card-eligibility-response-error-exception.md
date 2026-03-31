
# Replace Card Eligibility Response Error Exception

Represents the response for a card replacement eligibility check.

*This model accepts additional fields of type object.*

## Structure

`ReplaceCardEligibilityResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ReplacementOptions` | [`List<ReplaceCardOption>`](../../doc/models/replace-card-option.md) | Optional | The list of available card replacement options, each indicating the reason and eligibility for replacement. |
| `ReplacementDeliveryOptions` | [`List<ReplaceCardDeliveryOption>`](../../doc/models/replace-card-delivery-option.md) | Optional | The list of available delivery options for the replacement card, each indicating the method and eligibility. |
| `IsAddressChangedIn30Days` | `bool?` | Optional | Indicates whether the address associated with the account has changed within the last 30 days. |
| `LastAddressChangeDate` | `string` | Optional | The date of the most recent address change, if applicable. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "replacementOptions": [
    {
      "replaceReason": "replaceReason6",
      "isEligible": false
    },
    {
      "replaceReason": "replaceReason6",
      "isEligible": false
    },
    {
      "replaceReason": "replaceReason6",
      "isEligible": false
    }
  ],
  "replacementDeliveryOptions": [
    {
      "deliveryMethod": "deliveryMethod0",
      "isEligible": false
    },
    {
      "deliveryMethod": "deliveryMethod0",
      "isEligible": false
    }
  ],
  "isAddressChangedIn30Days": false,
  "lastAddressChangeDate": "lastAddressChangeDate6",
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

