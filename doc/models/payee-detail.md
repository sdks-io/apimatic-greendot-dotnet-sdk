
# Payee Detail

Payee Detail – Represents detailed information about a bill payee associated with an account.
Used to provide payee attributes such as identifier, status, type, name, address, and contact information in payee list and detail responses.

## Structure

`PayeeDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PayeeIdentifier` | `string` | Optional | The unique identifier assigned to the payee. |
| `PayeeStatus` | [`PayeeStatus1?`](../../doc/models/payee-status-1.md) | Optional | The status of the payee (e.g., Active, Inactive).<br>See Gd.Bos.DataTransfer.PayeeDetail.PayeeStatus. |
| `PayeeType` | [`PayeeType?`](../../doc/models/payee-type.md) | Optional | The type of payee (e.g., Merchant, Person).<br>See Gd.Bos.DataTransfer.PayeeDetail.PayeeType. |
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
  "payeeStatus": "active",
  "payeeType": "person",
  "name": "name0",
  "nickName": "nickName4"
}
```

