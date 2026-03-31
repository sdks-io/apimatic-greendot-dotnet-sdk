
# Disbursement Transaction Detail

Disbursement Transaction Detail – Represents detailed information about a disbursement transaction.
Used to provide transaction attributes such as identifiers, status, claim code, original transaction codes, source and destination entities, and additional options in transfer status and history responses.
Inherits common transaction properties from Gd.Bos.DataTransfer.Response.ResponseObjects.DisbursementTransferInfo.

## Structure

`DisbursementTransactionDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransferIdentifier` | `string` | Optional | The unique identifier of the transfer transaction. |
| `Status` | `string` | Optional | The current status of the transaction (e.g., "pending", "completed", "failed"). |
| `StatusReason` | `string` | Optional | The reason for the current status, if applicable (e.g., "insufficient funds", "expired"). |
| `ClaimCode` | `string` | Optional | The claim code associated with the transaction, if applicable (e.g., for cash pickup). |
| `ClaimCodeExpirationDate` | `string` | Optional | The expiration date of the claim code (format: yyyy-MM-dd), if applicable. |
| `OriginalTransactionCode` | `int?` | Optional | The original transaction code, if this transaction is related to a previous transaction. |
| `OriginalTransactionCodeDescription` | `string` | Optional | The description of the original transaction code, if applicable. |
| `OriginalTransactionSubCode` | `int?` | Optional | The original transaction sub-code, if this transaction is related to a previous transaction. |
| `Source` | [`DisbursementTransferEntity`](../../doc/models/disbursement-transfer-entity.md) | Optional | Disbursement Transfer Entity – Represents an entity involved in a disbursement transaction, such as the source or destination of a transfer.<br>Used to provide entity details including name, unique identifier, and additional metadata for transaction tracking and auditing. |
| `Destination` | [`DisbursementTransferEntity`](../../doc/models/disbursement-transfer-entity.md) | Optional | Disbursement Transfer Entity – Represents an entity involved in a disbursement transaction, such as the source or destination of a transfer.<br>Used to provide entity details including name, unique identifier, and additional metadata for transaction tracking and auditing. |
| `Options` | [`List<StringKeyValuePair>`](../../doc/models/string-key-value-pair.md) | Optional | Additional options or metadata for the transaction, represented as key-value pairs. |
| `Amount` | `double?` | Optional | Transaction Amount |
| `Currency` | `string` | Optional | Transaction Currency |
| `Description` | `string` | Optional | Transaction Description |
| `TransactionDate` | `string` | Optional | TransactionDate |
| `ExternalReferenceId` | `string` | Optional | ExternalReferenceId |

## Example (as JSON)

```json
{
  "transferIdentifier": "transferIdentifier0",
  "status": "status4",
  "statusReason": "statusReason2",
  "claimCode": "claimCode0",
  "claimCodeExpirationDate": "claimCodeExpirationDate2"
}
```

