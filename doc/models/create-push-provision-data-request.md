
# Create Push Provision Data Request

Represents a request to initiate push provisioning of a payment instrument to a digital wallet.
Contains all necessary data for the provisioning process, including wallet provider, account and instrument identifiers, and device-specific data.

## Structure

`CreatePushProvisionDataRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `WalletProvider` | [`WalletProvider?`](../../doc/models/wallet-provider.md) | Optional | Gets or sets the provider of the wallet to which the payment instrument will be provisioned. |
| `DeviceData` | [`DeviceData`](../../doc/models/device-data.md) | Optional | Container for device data related to push provisioning request |

## Example (as JSON)

```json
{
  "walletProvider": "samsung",
  "deviceData": {
    "nonce": "nonce0",
    "nonceSignature": "nonceSignature6",
    "publicCertData": "publicCertData8",
    "clientDeviceId": "clientDeviceId6",
    "clientWalletId": "clientWalletId4"
  }
}
```

