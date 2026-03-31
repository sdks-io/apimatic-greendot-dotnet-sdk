
# Create Payee Request

Create Payee Request – Represents the data required to create a new bill payee for an account.
Used to add a merchant or person payee, including all necessary address, contact, and account information.

## Structure

`CreatePayeeRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PayeeType` | `string` | Optional | The type of payee. Expected values: "Merchant" or "Person". |
| `Name` | `string` | Optional | The name of the payee (merchant or person). |
| `NickName` | `string` | Optional | An optional nickname for the payee. |
| `Address1` | `string` | Optional | The first line of the payee's address. |
| `Address2` | `string` | Optional | The second line of the payee's address (optional). |
| `City` | `string` | Optional | The city of the payee's address. |
| `State` | `string` | Optional | The state or province of the payee's address. |
| `Country` | `string` | Optional | The country of the payee's address (e.g., "US"). |
| `Zip` | `string` | Optional | The ZIP or postal code of the payee's address. |
| `AccountNumber` | `string` | Optional | The account number associated with the payee, if applicable. |
| `PhoneNumber` | `string` | Optional | The payee's phone number. |
| `Email` | `string` | Optional | The payee's email address. |
| `MerchantId` | `string` | Optional | The merchant ID for merchant payees (if applicable). |

## Example (as JSON)

```json
{
  "payeeType": "payeeType8",
  "name": "name6",
  "nickName": "nickName2",
  "address1": "address14",
  "address2": "address28"
}
```

