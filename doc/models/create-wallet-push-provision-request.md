
# Create Wallet Push Provision Request

## Structure

`CreateWalletPushProvisionRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `WalletProvider` | [`WalletProvider1?`](../../doc/models/wallet-provider-1.md) | Optional | Type of wallet for push provision |
| `IpAddress` | `string` | Optional | - |
| `AccountIdentifier` | `string` | Optional | - |
| `PaymentInstrumentIdentifier` | `string` | Optional | - |

## Example (as JSON)

```json
{
  "walletProvider": "Samsung",
  "ipAddress": "ipAddress4",
  "accountIdentifier": "accountIdentifier6",
  "paymentInstrumentIdentifier": "paymentInstrumentIdentifier2"
}
```

