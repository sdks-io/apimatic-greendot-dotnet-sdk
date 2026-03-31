
# Disbursement Update Transfer Request

Disbursement Update Transfer Request – Represents the data required to update a transfer, such as canceling a claim code.
Used to update the status or action type of a transfer for a given account and transfer identifier.

## Structure

`DisbursementUpdateTransferRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransactionActionType` | `string` | Optional | The action type for the transaction update (e.g., "cancel"). |

## Example (as JSON)

```json
{
  "transactionActionType": "transactionActionType4"
}
```

