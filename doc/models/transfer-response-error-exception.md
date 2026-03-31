
# Transfer Response Error Exception

Represents the response returned after processing a funds transfer request.
Contains details about the created transfer, including its identifier and status, as well as any associated accounts and fraud data.

*This model accepts additional fields of type object.*

## Structure

`TransferResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Transfer` | [`CreateTransfers`](../../doc/models/create-transfers.md) | Optional | Represents the details of a funds transfer created via the API.<br>Contains the unique transfer identifier and the current status of the transfer.<br>Used in transfer-related responses to provide tracking and status information for the initiated transaction. |
| `Accounts` | [`List<Account>`](../../doc/models/account.md) | Optional | A list of accounts involved in the transfer, such as the source and target accounts.<br>Each account object contains identifiers, product information, status, and other relevant data. |
| `FraudData` | `object` | Optional | Optional. A dictionary of key/value pairs containing fraud detection data associated with the transfer.<br>This data may be returned if fraud checks were performed during the transfer process. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "transfer": {
    "transferIdentifier": "transferIdentifier4",
    "transferStatus": "transferStatus4",
    "transferType": "transferType6"
  },
  "accounts": [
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

