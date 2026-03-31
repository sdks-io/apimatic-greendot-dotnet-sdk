
# Samples Account

Represents account details for the Samples enrollment process, including currency, terms acceptances, and fraud data.
Used to provide account-level information during onboarding or account creation.

## Structure

`SamplesAccount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Currency` | `string` | Optional | The currency code (e.g., "USD") for the account. |
| `TermsAcceptances` | [`List<TermsAcceptance>`](../../doc/models/terms-acceptance.md) | Optional | The list of terms and conditions acceptances for the account.<br>Each item represents a record of a user's acceptance of specific terms and conditions. |
| `FraudData` | `object` | Optional | Additional fraud-related data as key-value pairs for further analysis or processing. |

## Example (as JSON)

```json
{
  "currency": "currency2",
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
    }
  ],
  "fraudData": {
    "key0": {
      "key1": "val1",
      "key2": "val2"
    },
    "key1": {
      "key1": "val1",
      "key2": "val2"
    },
    "key2": {
      "key1": "val1",
      "key2": "val2"
    }
  }
}
```

