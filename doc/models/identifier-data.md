
# Identifier Data

Represents token and user identification details for a response.
Contains token name, user names, contact info, account and payment instrument identifiers, and additional metadata.
Used in token-related responses to provide comprehensive identification and context.

## Structure

`IdentifierData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Tokenname` | `string` | Optional | The token name associated with the user or account. |
| `Firstname` | `string` | Optional | The first name of the user. |
| `Lastname` | `string` | Optional | The last name of the user. |
| `Phone` | `string` | Optional | The phone number of the user. |
| `Email` | `string` | Optional | The email address of the user. |
| `Nickname` | `string` | Optional | The nickname assigned to the user. |
| `ProgramCode` | `string` | Optional | The program code associated with the user or token. |
| `ConsumerProfileDirectoryKey` | `long?` | Optional | The unique directory key for the consumer profile. |
| `PaymentInstrumentIdentifier` | `Guid?` | Optional | The unique identifier for the payment instrument. |
| `AccountIdentifier` | `Guid?` | Optional | The unique identifier for the account. |
| `LastTransactionDate` | `DateTime?` | Optional | The date of the last transaction associated with the token or account. |
| `Allowupdatetokenname` | `bool?` | Optional | Indicates whether the token name can be updated. |

## Example (as JSON)

```json
{
  "tokenname": "tokenname6",
  "firstname": "firstname4",
  "lastname": "lastname0",
  "phone": "phone4",
  "email": "email0"
}
```

