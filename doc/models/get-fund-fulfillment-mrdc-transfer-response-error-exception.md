
# Get Fund Fulfillment Mrdc Transfer Response Error Exception

Represents the response containing details of a fund fulfillment Mobile Remote Deposit Capture (MRDC) transfer.

*This model accepts additional fields of type object.*

## Structure

`GetFundFulfillmentMrdcTransferResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Transfer` | [`FundFulfillmentMrdcTransfer`](../../doc/models/fund-fulfillment-mrdc-transfer.md) | Optional | Represents the details of a fund fulfillment Mobile Remote Deposit Capture (MRDC) transfer. |
| `FraudData` | `object` | Optional | Additional fraud detection data associated with the transfer, represented as key/value pairs. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "transfer": {
    "accountIdentifier": "accountIdentifier0",
    "transferIdentifier": "transferIdentifier4",
    "transferStatus": "transferStatus4",
    "checkAmount": 135.6,
    "checkSubmitDate": "checkSubmitDate6"
  },
  "fraudData": {
    "key0": {
      "key1": "val1",
      "key2": "val2"
    },
    "key1": {
      "key1": "val1",
      "key2": "val2"
    },
    "key2": {
      "key1": "val1",
      "key2": "val2"
    }
  },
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

