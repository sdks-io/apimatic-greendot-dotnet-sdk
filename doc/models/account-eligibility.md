
# Account Eligibility

Represents the eligibility status of a Green Dot account for specific actions or changes.
Contains information about whether the account is eligible to update contact details such as address, email, or phone number.

## Structure

`AccountEligibility`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ContactChangeEligibility` | [`ContactChangeEligibility`](../../doc/models/contact-change-eligibility.md) | Optional | Represents the eligibility of a Green Dot account to update specific contact information.<br>Contains lists of eligible or ineligible contact types (address, email, phone) that can be changed,<br>based on business rules, account status, or regulatory requirements. |

## Example (as JSON)

```json
{
  "contactChangeEligibility": {
    "address": [
      "address0"
    ],
    "email": [
      "email2",
      "email3"
    ],
    "phone": [
      "phone9",
      "phone0",
      "phone1"
    ]
  }
}
```

