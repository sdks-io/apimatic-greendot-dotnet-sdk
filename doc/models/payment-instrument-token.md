
# Payment Instrument Token

Container for data related to provisioning token

## Structure

`PaymentInstrumentToken`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentIdentifier` | `string` | Optional | Unique identifier of a card number |
| `DeviceId` | `string` | Optional | Device Id |
| `Last4Pan` | `string` | Optional | Last 4 digits of the card number |
| `Dpanid` | `string` | Optional | Network proxy representation of a digital card number. Will be unique to a device |
| `Fpanid` | `string` | Optional | Network proxy representation of a payment identifier. Will be consistent across devices |
| `Par` | `string` | Optional | Network proxy representation of an account. Will be consistent across payment identifiers |
| `Last4Dpan` | `string` | Optional | Last 4 digits of a digital card number |
| `Wallet` | `string` | Optional | Digital wallet the payment identifier is provisioned into |
| `WalletType` | `string` | Optional | The type of wallet |
| `Status` | `string` | Optional | Status of the digital card number |
| `PaymentNetworkOperator` | `string` | Optional | payment network the card belongs to |

## Example (as JSON)

```json
{
  "paymentIdentifier": "paymentIdentifier8",
  "deviceId": "deviceId2",
  "last4Pan": "last4Pan6",
  "DPANID": "DPANID8",
  "FPANID": "FPANID0"
}
```

