
# Card Profile Information

Represents the profile information for a single external card, including token, expiration, and network details.

## Structure

`CardProfileInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CustomerToken` | `string` | Optional | The unique customer token associated with the external card. |
| `LinkId` | `string` | Optional | The unique link identifier for the external card. |
| `ExpirationYear` | `string` | Optional | The expiration year of the external card (e.g., "2027"). |
| `ExpirationMonth` | `string` | Optional | The expiration month of the external card (e.g., "08"). |
| `Last4Digits` | `string` | Optional | The last four digits of the external card number. |
| `Bin` | `string` | Optional | The Bank Identification Number (BIN) of the external card. |
| `Network` | `string` | Optional | The payment network of the external card (e.g., "Visa", "Mastercard"). |

## Example (as JSON)

```json
{
  "customerToken": "customerToken0",
  "linkId": "linkId8",
  "expirationYear": "expirationYear6",
  "expirationMonth": "expirationMonth8",
  "last4Digits": "last4Digits2"
}
```

