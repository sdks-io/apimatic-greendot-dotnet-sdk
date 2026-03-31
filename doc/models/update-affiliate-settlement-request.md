
# Update Affiliate Settlement Request

Represents a request to update affiliate settlement details.
Contains settlement rail, frequency, bank information, description, and encrypted data.
Used to securely transmit affiliate settlement updates, including sensitive banking information.

## Structure

`UpdateAffiliateSettlementRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SettlementRail` | `string` | Optional | The settlement rail used for processing the affiliate settlement (e.g., ACH, Wire). |
| `Frequency` | `string` | Optional | The frequency of the affiliate settlement (e.g., daily, weekly, monthly). |
| `BankName` | `string` | Optional | The name of the bank associated with the affiliate settlement. |
| `Description` | `string` | Optional | An optional description for the affiliate settlement. |
| `EncryptedData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |

## Example (as JSON)

```json
{
  "settlementRail": "settlementRail6",
  "frequency": "frequency0",
  "bankName": "bankName0",
  "description": "description6",
  "encryptedData": {
    "version": "version4",
    "ephemeralPublicKey": "ephemeralPublicKey4",
    "publicKeyHash": "publicKeyHash0",
    "data": "data8"
  }
}
```

