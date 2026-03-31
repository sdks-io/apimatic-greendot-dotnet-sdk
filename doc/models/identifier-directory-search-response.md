
# Identifier Directory Search Response

Represents identifier details for a contact in a directory search response.
Contains token name, user names, contact info, account and payment instrument identifiers, and additional metadata.

## Structure

`IdentifierDirectorySearchResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Tokenname` | `string` | Optional | The token name associated with the contact. |
| `Firstname` | `string` | Optional | The first name of the contact. |
| `Lastname` | `string` | Optional | The last name of the contact. |
| `Phone` | `string` | Optional | The phone number of the contact. |
| `Email` | `string` | Optional | The email address of the contact. |
| `Nickname` | `string` | Optional | The nickname assigned to the contact. |
| `ProgramCode` | `string` | Optional | The program code associated with the contact. |
| `ConsumerProfileDirectoryKey` | `long?` | Optional | The unique directory key for the consumer profile associated with the contact. |
| `PaymentInstrumentIdentifier` | `Guid?` | Optional | The unique identifier for the payment instrument associated with the contact. |
| `AccountIdentifier` | `Guid?` | Optional | The unique identifier for the account associated with the contact. |

## Example (as JSON)

```json
{
  "tokenname": "tokenname2",
  "firstname": "firstname0",
  "lastname": "lastname4",
  "phone": "phone8",
  "email": "email4"
}
```

