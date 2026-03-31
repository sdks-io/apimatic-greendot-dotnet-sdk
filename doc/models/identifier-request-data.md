
# Identifier Request Data

Represents token and user identification details for a request.
Contains token name, user names, contact info, account and payment instrument identifiers, and additional metadata.
Used in token-related requests to provide comprehensive identification and context.

## Structure

`IdentifierRequestData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Tokenname` | `string` | Optional | The token name associated with the user or account. |
| `Firstname` | `string` | Optional | The first name of the user. |
| `Lastname` | `string` | Optional | The last name of the user. |
| `Phone` | `string` | Optional | The phone number of the user. |
| `Email` | `string` | Optional | The email address of the user. |
| `Nickname` | `string` | Optional | The nickname assigned to the user. |
| `ConsumerProfileDirectoryKey` | `long?` | Optional | The unique directory key for the consumer profile. |
| `PaymentInstrumentIdentifier` | `Guid?` | Optional | The unique identifier for the payment instrument. |
| `AccountIdentifier` | `Guid?` | Optional | The unique identifier for the account. |

## Example (as JSON)

```json
{
  "tokenname": "tokenname2",
  "firstname": "firstname0",
  "lastname": "lastname6",
  "phone": "phone2",
  "email": "email4"
}
```

