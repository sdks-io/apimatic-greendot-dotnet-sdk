
# Provision Config

Container for data related to push provisioning config

## Structure

`ProvisionConfig`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `WalletProvider` | [`WalletProvider2?`](../../doc/models/wallet-provider-2.md) | Optional | Provider of wallet for provisioning. |
| `TokenServiceProviderEncryptionVersion` | `string` | Optional | Reference to internal encryption version to be used when create push provisioning data is called with associated walletProvider. |
| `PaymentNetworkOperator` | `string` | Optional | Identifier for payment network operator (Visa/MasterCard/Discover/QUICPay) |

## Example (as JSON)

```json
{
  "walletProvider": "Apple",
  "tokenServiceProviderEncryptionVersion": "tokenServiceProviderEncryptionVersion2",
  "paymentNetworkOperator": "paymentNetworkOperator2"
}
```

