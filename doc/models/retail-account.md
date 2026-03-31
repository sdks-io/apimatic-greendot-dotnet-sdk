
# Retail Account

Represents account details for retail card enrollment, including product code, currency, terms acceptances, and fraud data.
Used to provide account-level information during onboarding or account creation for retail card products.

## Structure

`RetailAccount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProductCode` | `string` | Optional | The product code that identifies the type of retail card or product (e.g., card program, account type). |
| `Currency` | `string` | Optional | The currency code (e.g., "USD") for the retail account. |
| `TermsAcceptances` | [`List<TermsAcceptance>`](../../doc/models/terms-acceptance.md) | Optional | The list of terms and conditions acceptances for the retail account.<br>Each item represents a record of a user's acceptance of specific terms and conditions. |
| `FraudData` | `object` | Optional | Optional. Additional fraud-related data as key-value pairs for further analysis or processing. |

## Example (as JSON)

```json
{
  "productCode": "productCode8",
  "currency": "currency0",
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
    }
  }
}
```

