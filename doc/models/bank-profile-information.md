
# Bank Profile Information

Bank Profile Information – Contains details about a linked bank account, including account and holder information.
Inherits card and profile properties from Gd.Bos.DataTransfer.Response.ProfileInformation.

## Structure

`BankProfileInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentInstrumentType` | `string` | Optional | The type of payment instrument (e.g., BankAccount, Card). |
| `AbaRoutingNumber` | `string` | Optional | ABA routing number for the bank account. |
| `BankAccountNumber` | `string` | Optional | Bank account number. |
| `BankAccountType` | `string` | Optional | Type of bank account (e.g., Checking, Savings). |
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
  "paymentInstrumentType": "paymentInstrumentType8",
  "abaRoutingNumber": "abaRoutingNumber8",
  "bankAccountNumber": "bankAccountNumber6",
  "bankAccountType": "bankAccountType0",
  "bankName": "bankName2"
}
```

