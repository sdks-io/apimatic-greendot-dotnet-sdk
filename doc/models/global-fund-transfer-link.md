
# Global Fund Transfer Link

Global Fund Transfer Link – Represents the status and details of the link between a card and an external account for global fund transfer operations.
Used to convey the link identifier, funds availability, and current status of the linked card.

## Structure

`GlobalFundTransferLink`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `LinkId` | `string` | Optional | Unique identifier for the link relation between the card and the external account. |
| `FundsAvailability` | `string` | Optional | Availability of funds for the linked card (e.g., Immediate, NextBusinessDay, TwoToFiveBusinessDays). |
| `Status` | `string` | Optional | Status of the linked card (e.g., Active, Inactive, Deleted, Expired, Blocked). |

## Example (as JSON)

```json
{
  "linkId": "\n            00000000-0000-0000-0000-000000000000\n            ",
  "fundsAvailability": "\n            Immediate\n            ",
  "status": "\n            Active\n            "
}
```

