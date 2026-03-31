
# Contact Change Eligibility

Represents the eligibility of a Green Dot account to update specific contact information.
Contains lists of eligible or ineligible contact types (address, email, phone) that can be changed,
based on business rules, account status, or regulatory requirements.

## Structure

`ContactChangeEligibility`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Address` | `List<string>` | Optional | A list of address types (e.g., "home", "mailing") that are eligible for update on the account.<br>If the list is empty or missing, address changes may not be allowed. |
| `Email` | `List<string>` | Optional | A list of email types (e.g., "primary", "secondary") that are eligible for update on the account.<br>If the list is empty or missing, email changes may not be allowed. |
| `Phone` | `List<string>` | Optional | A list of phone types (e.g., "mobile", "home", "work") that are eligible for update on the account.<br>If the list is empty or missing, phone number changes may not be allowed. |

## Example (as JSON)

```json
{
  "address": [
    "address6",
    "address7",
    "address8"
  ],
  "email": [
    "email6",
    "email7",
    "email8"
  ],
  "phone": [
    "phone3"
  ]
}
```

