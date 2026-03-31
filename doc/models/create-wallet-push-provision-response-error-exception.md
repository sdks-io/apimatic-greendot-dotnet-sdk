
# Create Wallet Push Provision Response Error Exception

*This model accepts additional fields of type object.*

## Structure

`CreateWalletPushProvisionResponseErrorException`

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
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "walletPushProvisionKey": 180,
  "walletProvider": "walletProvider6",
  "paymentInstrumentIdentifier": "00000982-0000-0000-0000-000000000000",
  "ipAddress": "ipAddress6",
  "piiStatus": "piiStatus4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

