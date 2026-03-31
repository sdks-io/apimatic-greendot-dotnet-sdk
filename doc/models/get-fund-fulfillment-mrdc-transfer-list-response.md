
# Get Fund Fulfillment Mrdc Transfer List Response

Represents the response containing a list of fund fulfillment Mobile Remote Deposit Capture (MRDC) transfers.

## Structure

`GetFundFulfillmentMrdcTransferListResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Transfers` | [`List<FundFulfillmentMrdcTransfer>`](../../doc/models/fund-fulfillment-mrdc-transfer.md) | Optional | The list of fund fulfillment MRDC transfers for the account. |
| `FraudData` | `object` | Optional | Additional fraud detection data associated with the transfers, represented as key/value pairs. |
| `TotalRecordCount` | `int?` | Optional | The total number of fund fulfillment MRDC transfer records matching the request criteria. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "transfers": [
    {
      "accountIdentifier": "accountIdentifier6",
      "transferIdentifier": "transferIdentifier0",
      "transferStatus": "transferStatus8",
      "checkAmount": 21.36,
      "checkSubmitDate": "checkSubmitDate0"
    }
  ],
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
  "totalRecordCount": 62,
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

