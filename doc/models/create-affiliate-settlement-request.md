
# Create Affiliate Settlement Request

Represents a request to create an affiliate settlement.
Contains affiliate identification, settlement rail, frequency, bank details, description, and encrypted data.
Used to initiate the creation of a settlement for an affiliate, including secure transmission of sensitive banking information.

## Structure

`CreateAffiliateSettlementRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AffiliateIdentifier` | `string` | Optional | The unique identifier for the affiliate for whom the settlement is being created. |
| `SettlementRail` | `string` | Optional | The settlement rail to be used for the affiliate settlement (e.g., ACH, Wire). |
| `Frequency` | `string` | Optional | The frequency of the settlement (e.g., daily, weekly, monthly). |
| `BankName` | `string` | Optional | The name of the bank associated with the affiliate settlement. |
| `Description` | `string` | Optional | An optional description for the affiliate settlement. |
| `EncryptedData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |

## Example (as JSON)

```json
{
  "affiliateIdentifier": "affiliateIdentifier6",
  "settlementRail": "settlementRail2",
  "frequency": "frequency6",
  "bankName": "bankName6",
  "description": "description0"
}
```

