
# Create Transfers Ach

## Structure

`CreateTransfersAch`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransferIdentifier` | `string` | Optional | Required: The unique identifier assigned to the ACH transfer. This value is used for tracking and idempotency. |
| `TransferStatus` | `string` | Optional | Required: The current status of the ACH transfer (e.g., "pending", "completed", "failed").<br>Indicates the processing state of the transfer. |
| `PublicToken` | `string` | Optional | A public token associated with the transfer, which can be used by clients for secure reference or follow-up actions. |
| `Accounts` | [`List<Account>`](../../doc/models/account.md) | Optional | A list of accounts involved in the transfer, including source and destination account details.<br>Each account object contains identifiers, product information, status, and other relevant data. |
| `FraudData` | `object` | Optional | Conditional: A dictionary of key/value pairs containing fraud detection data associated with the transaction.<br>This data may be returned if fraud checks were performed during the transfer process. |

## Example (as JSON)

```json
{
  "transferIdentifier": "transferIdentifier6",
  "transferStatus": "transferStatus8",
  "publicToken": "publicToken4",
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
}
```

