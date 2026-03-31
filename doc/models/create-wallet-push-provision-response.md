
# Create Wallet Push Provision Response

## Structure

`CreateWalletPushProvisionResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `WalletPushProvisionKey` | `long?` | Optional | - |
| `WalletProvider` | `string` | Optional | - |
| `PaymentInstrumentIdentifier` | `Guid?` | Optional | - |
| `IpAddress` | `string` | Optional | - |
| `PiiStatus` | `string` | Optional | - |
| `PiiStatusDate` | `DateTime?` | Optional | - |
| `PciStatus` | `string` | Optional | - |
| `PciStatusDate` | `DateTime?` | Optional | - |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "walletPushProvisionKey": 236,
  "walletProvider": "walletProvider2",
  "paymentInstrumentIdentifier": "000011ba-0000-0000-0000-000000000000",
  "ipAddress": "ipAddress0",
  "piiStatus": "piiStatus8"
}
```

