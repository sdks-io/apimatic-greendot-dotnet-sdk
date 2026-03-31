
# Assess Update Transfer Request

Represents a request to assess the eligibility, risk, and prerequisites for updating a transfer.
Inherits all properties from Gd.Bos.DataTransfer.Request.UpdateTransferRequest and is used to validate and pre-check a transfer update operation
before execution, including authorization type, transfer endpoint, device information, and debit-to-negative settings.
This assessment helps ensure compliance, risk mitigation, and business rule validation prior to performing the actual update.

## Structure

`AssessUpdateTransferRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransferAuthorizationType` | `string` | Optional | The type of authorization being requested for the transfer update (e.g., "execute", "hold", "accept", "cancel", "reject", "system", "reverse").<br>Determines the intended action for the transfer update. |
| `TransferEndpoint` | [`UpdateTransferEndpoint`](../../doc/models/update-transfer-endpoint.md) | Optional | Represents the endpoint details for updating a transfer, such as the source or target of funds.<br>Contains information about the endpoint type, unique identifier, and card data (encrypted or unencrypted) used in the transfer update process.<br>Used to specify or modify the source or destination for a transfer during an update operation. |
| `DebitToNegative` | `bool?` | Optional | Indicates whether the update allows the account to be debited to a negative balance (true if allowed). |
| `Device` | [`DeviceInfo`](../../doc/models/device-info.md) | Optional | Represents device-specific information used when initiating a transfer or other sensitive operation.<br>Contains details about the device and network, such as device ID, make, model, operating system, and IP addresses.<br>Used for device identification, risk assessment, auditing, and fraud prevention. |

## Example (as JSON)

```json
{
  "transferAuthorizationType": "transferAuthorizationType2",
  "transferEndpoint": {
    "isSource": false,
    "transferEndPointType": "transferEndPointType4",
    "identifier": "identifier6",
    "encryptedCardData": {
      "version": "version8",
      "ephemeralPublicKey": "ephemeralPublicKey0",
      "publicKeyHash": "publicKeyHash4",
      "data": "data2"
    }
  },
  "debitToNegative": false,
  "device": {
    "deviceId": "deviceId6",
    "deviceMake": "deviceMake0",
    "deviceVersion": "deviceVersion4",
    "deviceOS": "deviceOS8",
    "deviceOSVersion": "deviceOSVersion2"
  }
}
```

