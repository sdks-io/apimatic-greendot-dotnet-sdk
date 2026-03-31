
# Terms Acceptance

Represents a record of a user's acceptance of specific terms and conditions.
Contains the identifier of the terms, the date and time of acceptance, and a flag indicating whether the terms were accepted.
Used to track user consent for legal, compliance, or business requirements during onboarding or other operations.

## Structure

`TermsAcceptance`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TermsIdentifier` | `string` | Optional | The unique identifier for the terms and conditions that were presented to the user. |
| `TermsAcceptanceDateTime` | `string` | Optional | The date and time when the user accepted the terms, typically in ISO 8601 format (e.g., "2023-07-01T12:34:56Z"). |
| `TermsAcceptanceFlag` | `bool?` | Optional | Indicates whether the user accepted the terms (true) or declined (false). |

## Example (as JSON)

```json
{
  "termsIdentifier": "termsIdentifier0",
  "termsAcceptanceDateTime": "termsAcceptanceDateTime2",
  "termsAcceptanceFlag": false
}
```

