
# Bank Data

Represents bank information required for wire transfers or ACH transactions.
Contains the routing number and the name of the financial institution involved in the transaction.
Used to identify intermediary or beneficiary banks in payment operations.

## Structure

`BankData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RoutingNumber` | `string` | Optional | The routing number (ABA number) of the bank.<br>Used to identify the financial institution for wire or ACH transactions. |
| `BankName` | `string` | Optional | The name of the bank or financial institution. |

## Example (as JSON)

```json
{
  "routingNumber": "routingNumber4",
  "bankName": "bankName8"
}
```

