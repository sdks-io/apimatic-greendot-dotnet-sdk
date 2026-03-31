
# Credit Builder Payment Response Error Exception

*This model accepts additional fields of type object.*

## Structure

`CreditBuilderPaymentResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransferIdentifier` | `string` | Required | Required : TransferIdentifier<br><br>**Constraints**: *Minimum Length*: `1` |
| `TransferStatus` | `string` | Optional | Required : Transfer status |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "transferIdentifier": "transferIdentifier0",
  "transferStatus": "transferStatus8",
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

