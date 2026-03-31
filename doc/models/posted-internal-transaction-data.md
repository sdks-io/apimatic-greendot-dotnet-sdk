
# Posted Internal Transaction Data

Represents internal transaction data for posted transactions.

## Structure

`PostedInternalTransactionData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransferIdentifier` | `string` | Optional | Unique identifier for the transfer associated with this transaction. |
| `AdjustmentIdentifier` | `string` | Optional | Unique identifier for the adjustment associated with this transaction. |
| `AchCategoryCode` | `string` | Optional | ACH category code for the transaction. |
| `AdjustmentType` | `string` | Optional | The type of adjustment applied to the transaction. |
| `TransactionDescriptionData` | `object` | Optional | Additional transaction description data as key-value pairs. |
| `Description` | `string` | Optional | Human-readable description of the transaction. |
| `BankData` | [`BankAccount`](../../doc/models/bank-account.md) | Optional | Container for bank account details. |
| `RetailSaleData` | [`RetailSaleData`](../../doc/models/retail-sale-data.md) | Optional | Represents retail sale data associated with a transaction. |
| `TransferType` | [`TransferType1?`](../../doc/models/transfer-type-1.md) | Optional | The type of fund transfer for the transaction. |
| `PartnerAdjustmentType` | `string` | Optional | The partner-specific adjustment type, if applicable. |

## Example (as JSON)

```json
{
  "transferIdentifier": "transferIdentifier0",
  "adjustmentIdentifier": "adjustmentIdentifier8",
  "achCategoryCode": "achCategoryCode6",
  "adjustmentType": "adjustmentType6",
  "transactionDescriptionData": {
    "key0": {
      "key1": "val1",
      "key2": "val2"
    }
  }
}
```

