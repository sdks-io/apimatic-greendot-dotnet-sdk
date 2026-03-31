
# Network Transaction Data

Represents network-specific transaction data, such as merchant, authorization, and card network details.

## Structure

`NetworkTransactionData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AuthorizationDateTime` | `string` | Optional | The date and time when the transaction was authorize. |
| `CashBackAmount` | `double?` | Optional | The amount of cash back provided as part of the transaction. |
| `LocalTransactionData` | [`LocalTransactionData`](../../doc/models/local-transaction-data.md) | Optional | Represents the data for a local transaction, including the amount and currency. |
| `CardAcceptor` | [`CardAcceptor`](../../doc/models/card-acceptor.md) | Optional | Represents the card acceptor involved in a transaction. |
| `MerchantCategory` | `string` | Optional | The merchant category for the transaction. |
| `MerchantCategoryCode` | `string` | Optional | The merchant category code (MCC) for the transaction. |
| `NetworkName` | `string` | Optional | The name of the card network that processed the transaction (e.g., "Visa", "Mastercard"). |
| `AuthorizedTransactionData` | [`AuthorizedTransactionData`](../../doc/models/authorized-transaction-data.md) | Optional | Represents additional authorization data for a transaction. |

## Example (as JSON)

```json
{
  "authorizationDateTime": "authorizationDateTime0",
  "cashBackAmount": 58.02,
  "localTransactionData": {
    "amount": 137.1,
    "currency": "currency8"
  },
  "cardAcceptor": {
    "merchantId": "merchantId6",
    "merchantName": "merchantName0",
    "merchantIndustryCode": "merchantIndustryCode0",
    "merchantIndustryCategory": "merchantIndustryCategory4",
    "merchantIndustryDescription": "merchantIndustryDescription2"
  },
  "merchantCategory": "merchantCategory4"
}
```

