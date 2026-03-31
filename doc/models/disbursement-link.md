
# Disbursement Link

Disbursement Link – Represents a link or reference to a disbursement resource, such as a bank card, cash, or ACH disbursement.
Used to provide details about the disbursement link, including its identifier, URI, status, funds availability, and card association type.

## Structure

`DisbursementLink`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `LinkId` | `string` | Optional | The unique identifier for the disbursement link. |
| `Uri` | `string` | Optional | The URI or resource locator for the disbursement link. |
| `Status` | `string` | Optional | The current status of the disbursement link (e.g., "active", "inactive", "pending"). |
| `FundsAvailability` | `string` | Optional | The funds availability status or date for the disbursement (e.g., "immediate", "2025-07-23"). |
| `CardAssociationType` | `string` | Optional | The card association type for the disbursement link, if applicable (e.g., "Visa", "Mastercard"). |

## Example (as JSON)

```json
{
  "linkId": "linkId0",
  "uri": "uri8",
  "status": "status6",
  "fundsAvailability": "fundsAvailability8",
  "cardAssociationType": "cardAssociationType8"
}
```

