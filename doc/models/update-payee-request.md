
# Update Payee Request

Update Payee Request – Represents the data required to update an existing bill payee for an account.
Used to update payee details such as name, type, address, and contact information for a merchant or person payee.

## Structure

`UpdatePayeeRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PayeeIdentifier` | `string` | Optional | The unique identifier of the payee to update.<br>Must be a valid GUID. |
| `PayeeType` | `string` | Optional | The type of payee. Expected values: "Merchant" or "Person". |
| `Name` | `string` | Optional | The name of the payee (merchant or person). |
| `NickName` | `string` | Optional | An optional nickname for the payee. |
| `Address1` | `string` | Optional | The first line of the payee's address. |
| `Address2` | `string` | Optional | The second line of the payee's address (optional). |
| `City` | `string` | Optional | The city of the payee's address. |
| `State` | `string` | Optional | The state or province of the payee's address. |
| `Zip` | `string` | Optional | The ZIP or postal code of the payee's address. |
| `Country` | `string` | Optional | The country of the payee's address (e.g., "US"). |
| `AccountNumber` | `string` | Optional | The account number associated with the payee, if applicable. |
| `PhoneNumber` | `string` | Optional | The payee's phone number. |
| `Email` | `string` | Optional | The payee's email address. |

## Example (as JSON)

```json
{
  "payeeIdentifier": "payeeIdentifier4",
  "payeeType": "payeeType4",
  "name": "name0",
  "nickName": "nickName6",
  "address1": "address18"
}
```

