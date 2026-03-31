
# Posting Info

Represents posting information for a partial MRDC (Mobile Remote Deposit Capture) transaction.
Contains details about the posting token, transaction amount, deposit date, and transfer type.
Used to record and transfer posting details for check deposit transactions, supporting reconciliation, posting workflows, and audit trails.

## Structure

`PostingInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PostingInfoToken` | `string` | Optional | The unique token or identifier for this posting record. |
| `Amount` | `double?` | Optional | The amount associated with this posting record. |
| `DepositDate` | `string` | Optional | The date the deposit was made, typically in ISO 8601 format. |
| `TransferType` | `string` | Optional | The type of transfer for this posting (e.g., "Credit", "Debit"). |

## Example (as JSON)

```json
{
  "postingInfoToken": "postingInfoToken2",
  "amount": 85.7,
  "depositDate": "depositDate8",
  "transferType": "transferType4"
}
```

