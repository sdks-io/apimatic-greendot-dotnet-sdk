
# External Card

Represents an external payment card associated with a customer account, including cardholder, network, and eligibility information.
Used for managing external cards for funding or withdrawal operations, and for displaying card details in account management interfaces.
Contains identifiers, encrypted and unencrypted expiration, cardholder details, address, eligibility flags, and masked card data.

## Structure

`ExternalCard`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountExternalPaymentIdentifier` | `Guid?` | Optional | The unique identifier for the external payment card. |
| `ExpirationDate` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `Network` | `string` | Optional | The card network (e.g., "Visa", "Mastercard", "Amex"). |
| `BankName` | `string` | Optional | The name of the issuing bank. |
| `NickName` | `string` | Optional | The nickname assigned to the card by the user. |
| `FirstName` | `string` | Optional | The first name of the cardholder. |
| `LastName` | `string` | Optional | The last name of the cardholder. |
| `Address` | `string` | Optional | The billing address associated with the card. |
| `City` | `string` | Optional | The city of the billing address. |
| `State` | `string` | Optional | The state or province of the billing address. |
| `Zip` | `string` | Optional | The ZIP or postal code of the billing address. |
| `FundingEligible` | `bool?` | Optional | Indicates whether the card is eligible for funding operations (can receive deposits). |
| `WithdrawalEligible` | `bool?` | Optional | Indicates whether the card is eligible for withdrawal operations. |
| `Last4Pan` | `string` | Optional | The last four digits of the card's primary account number (PAN). |

## Example (as JSON)

```json
{
  "accountExternalPaymentIdentifier": "00000220-0000-0000-0000-000000000000",
  "expirationDate": {
    "version": "version0",
    "ephemeralPublicKey": "ephemeralPublicKey2",
    "publicKeyHash": "publicKeyHash6",
    "data": "data4"
  },
  "network": "network4",
  "bankName": "bankName4",
  "nickName": "nickName4"
}
```

