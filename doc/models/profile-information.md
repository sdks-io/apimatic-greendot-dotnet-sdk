
# Profile Information

Profile Information – Contains details about a linked card, including cardholder, bank, and link status.
Inherits card properties from Gd.Bos.DataTransfer.Response.CardProfileInformation.

## Structure

`ProfileInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BankName` | `string` | Optional | The name of the bank associated with the card. |
| `FirstName` | `string` | Optional | Cardholder's first name. |
| `LastName` | `string` | Optional | Cardholder's last name. |
| `NickName` | `string` | Optional | Cardholder's nickname for the card. |
| `ZipCode` | `string` | Optional | ZIP code associated with the cardholder's address. |
| `LinkDate` | `DateTime?` | Optional | The date the card was linked to the profile. |
| `Status` | `string` | Optional | The status of the card link (e.g., Active, Inactive, Deleted). |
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
  "bankName": "bankName8",
  "firstName": "firstName8",
  "lastName": "lastName0",
  "nickName": "nickName8",
  "zipCode": "zipCode8"
}
```

