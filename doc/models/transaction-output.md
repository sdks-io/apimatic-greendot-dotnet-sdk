
# Transaction Output

Transaction Output – Represents the details of a disbursement transaction.
Used to provide transaction attributes such as identifiers, status, claim code, fees, allowed amount, funds availability, and description in transfer-related responses.

## Structure

`TransactionOutput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransferIdentifier` | `string` | Optional | The unique identifier of the transfer transaction. |
| `Status` | `string` | Optional | The current status of the transaction (e.g., "pending", "completed", "failed"). |
| `ClaimCode` | `string` | Optional | The claim code associated with the transaction, if applicable.<br>Used for claimable disbursements such as cash pickup. |
| `ClaimExpirationDate` | `string` | Optional | The expiration date of the claim code (format: yyyy-MM-dd), if applicable. |
| `Fees` | [`List<Fees>`](../../doc/models/fees.md) | Optional | The list of fees applied to the transaction.<br>Each item contains the fee amount and fee type. |
| `AllowedAmount` | `string` | Optional | The allowed amount for the transaction, as a string (e.g., "100.00"). |
| `FundsAvailability` | `string` | Optional | The funds availability status or date for the transaction. |
| `ExternalReferenceId` | `string` | Optional | The external reference identifier associated with the transaction, if any. |
| `Description` | `string` | Optional | The description or memo for the transaction. |

## Example (as JSON)

```json
{
  "transferIdentifier": "transferIdentifier4",
  "status": "status0",
  "claimCode": "claimCode4",
  "claimExpirationDate": "claimExpirationDate2",
  "fees": [
    {
      "feeAmount": 100.86,
      "feeType": "feeType4"
    },
    {
      "feeAmount": 100.86,
      "feeType": "feeType4"
    },
    {
      "feeAmount": 100.86,
      "feeType": "feeType4"
    }
  ]
}
```

