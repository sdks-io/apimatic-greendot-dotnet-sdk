
# Affiliate Settlement

Represents an affiliate settlement entity with status, frequency, rail, and related affiliate information.
Used in API responses to convey affiliate settlement details.

## Structure

`AffiliateSettlement`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AffiliateSettlementIdentifier` | `string` | Optional | The unique identifier for the affiliate settlement. |
| `BankName` | `string` | Optional | The name of the bank associated with the affiliate settlement. |
| `Description` | `string` | Optional | The description of the affiliate settlement. |
| `AffiliateSettlementStatus` | [`AffiliateSettlementStatus?`](../../doc/models/affiliate-settlement-status.md) | Optional | The status of the affiliate settlement. |
| `Frequency` | [`Frequency?`](../../doc/models/frequency.md) | Optional | The frequency of the affiliate settlement. |
| `SettlementRail` | [`SettlementRail?`](../../doc/models/settlement-rail.md) | Optional | The settlement rail used for the affiliate settlement. |
| `EncryptedData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `Affiliate` | [`Affiliate`](../../doc/models/affiliate.md) | Optional | Represents an affiliate entity with onboarding status and address information.<br>Used in API responses to convey affiliate details. |

## Example (as JSON)

```json
{
  "affiliateSettlementIdentifier": "affiliateSettlementIdentifier6",
  "bankName": "bankName4",
  "description": "description0",
  "affiliateSettlementStatus": "Denied",
  "frequency": "PerUse"
}
```

