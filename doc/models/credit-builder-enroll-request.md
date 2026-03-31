
# Credit Builder Enroll Request

Represents a request to enroll a user in the Credit Builder program.
Contains the account identifier and a list of terms acceptances required for enrollment.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`CreditBuilderEnrollRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | Gets or sets the unique identifier for the account to be enrolled in the Credit Builder program. |
| `TermsAcceptances` | [`List<TermsAcceptance>`](../../doc/models/terms-acceptance.md) | Optional | Gets or sets the list of terms and conditions acceptances required for enrollment.<br>Each item represents a record of the user's acceptance of specific terms. |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier2",
  "termsAcceptances": [
    {
      "termsIdentifier": "termsIdentifier0",
      "termsAcceptanceDateTime": "termsAcceptanceDateTime2",
      "termsAcceptanceFlag": false
    },
    {
      "termsIdentifier": "termsIdentifier0",
      "termsAcceptanceDateTime": "termsAcceptanceDateTime2",
      "termsAcceptanceFlag": false
    },
    {
      "termsIdentifier": "termsIdentifier0",
      "termsAcceptanceDateTime": "termsAcceptanceDateTime2",
      "termsAcceptanceFlag": false
    }
  ]
}
```

