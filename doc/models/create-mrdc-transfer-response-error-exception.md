
# Create Mrdc Transfer Response Error Exception

Represents the response returned after successfully creating a Mobile Remote Deposit Capture (MRDC) transfer.
Contains details about the submitted check deposit, including transfer status, identifiers, account information,
check deposit details, and any associated fraud data.

*This model accepts additional fields of type object.*

## Structure

`CreateMrdcTransferResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Transfer` | [`MrdcTransfer`](../../doc/models/mrdc-transfer.md) | Optional | Represents the details of a Mobile Remote Deposit Capture (MRDC) transfer.<br>Contains information about the submitted check deposit, including account and transfer identifiers,<br>transfer status, check deposit details, and the submission timestamp. |
| `FraudData` | `object` | Optional | Optional. A dictionary of key/value pairs containing fraud detection data associated with the MRDC transaction.<br>This data may be returned if fraud checks were performed during the check deposit process. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "transfer": {
    "accountIdentifier": "accountIdentifier0",
    "transferIdentifier": "transferIdentifier4",
    "transferStatus": "transferStatus4",
    "checkDeposit": {
      "checkDepositStatus": "checkDepositStatus4",
      "checkDepositSubStatus": "checkDepositSubStatus8",
      "transactionAmount": 76.28,
      "checkSubmitDate": "checkSubmitDate4",
      "fundsAvailableDate": "fundsAvailableDate4"
    },
    "submissionDateTime": "submissionDateTime8"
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

