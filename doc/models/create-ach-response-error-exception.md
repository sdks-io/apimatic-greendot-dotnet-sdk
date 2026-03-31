
# Create Ach Response Error Exception

Create ACH transfer response

*This model accepts additional fields of type object.*

## Structure

`CreateAchResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Transfer` | [`CreateTransfersAch`](../../doc/models/create-transfers-ach.md) | Optional | - |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "transfer": {
    "transferIdentifier": "transferIdentifier4",
    "transferStatus": "transferStatus4",
    "publicToken": "publicToken2",
    "accounts": [
      {
        "accountIdentifier": "accountIdentifier2",
        "accountReferenceNumber": "accountReferenceNumber2",
        "productCode": "productCode2",
        "productTierKey": 194,
        "cipLevel": "cipLevel8"
      },
      {
        "accountIdentifier": "accountIdentifier2",
        "accountReferenceNumber": "accountReferenceNumber2",
        "productCode": "productCode2",
        "productTierKey": 194,
        "cipLevel": "cipLevel8"
      }
    ],
    "fraudData": {
      "key0": {
        "key1": "val1",
        "key2": "val2"
      }
    }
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

