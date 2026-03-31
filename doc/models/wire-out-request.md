
# Wire Out Request

Represents a request to initiate a wire transfer (Wire Out) from a Green Dot account to an external beneficiary.
Contains all required information for processing a wire transfer, including identifiers, amount, currency, beneficiary details,
optional memo and OBI (Other Beneficiary Information), and intermediary bank data if applicable.

## Structure

`WireOutRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `WireIdentifier` | `string` | Optional | Required. The unique identifier for the wire transfer. Used for tracking, idempotency, and reference. |
| `Amount` | `double?` | Optional | Required. The amount to be transferred via wire. |
| `Currency` | `string` | Optional | Required. The ISO 4217 currency code for the transfer (e.g., "USD"). |
| `Obi` | `string` | Optional | Optional. Other Beneficiary Information (OBI) to be included with the wire transfer. |
| `Memo` | `string` | Optional | Optional. A memo or note to associate with the wire transfer. |
| `EncryptedBeneficiaryData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `IntermediaryBank` | [`BankData`](../../doc/models/bank-data.md) | Optional | Represents bank information required for wire transfers or ACH transactions.<br>Contains the routing number and the name of the financial institution involved in the transaction.<br>Used to identify intermediary or beneficiary banks in payment operations. |

## Example (as JSON)

```json
{
  "wireIdentifier": "wireIdentifier4",
  "amount": 161.54,
  "currency": "currency2",
  "obi": "obi8",
  "memo": "memo6"
}
```

