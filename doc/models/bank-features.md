
# Bank Features

Represents the set of payment features supported by a bank.
Indicates whether the bank supports Real-Time Payments (RTP) and Automated Clearing House (ACH) transactions.
Used to determine the types of payment operations that can be performed with the bank in eligibility and transfer scenarios.

## Structure

`BankFeatures`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Rtp` | `string` | Optional | Indicates the bank's support for Real-Time Payments (RTP).<br>Typical values: "enabled", "disabled", or other business-specific status indicators. |
| `Ach` | `string` | Optional | Indicates the bank's support for Automated Clearing House (ACH) transactions.<br>Typical values: "enabled", "disabled", or other business-specific status indicators. |

## Example (as JSON)

```json
{
  "rtp": "rtp6",
  "ach": "ach0"
}
```

