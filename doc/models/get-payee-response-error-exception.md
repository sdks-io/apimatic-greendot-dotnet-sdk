
# Get Payee Response Error Exception

Get Payee Response – Contains the details of a payee retrieved by its unique identifier.
Used to provide payee information such as status, type, name, address, and contact details for a specific account.

*This model accepts additional fields of type object.*

## Structure

`GetPayeeResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PayeeIdentifier` | `string` | Optional | The unique identifier of the payee. |
| `PayeeStatus` | `string` | Optional | The status of the payee (e.g., "active", "inactive"). |
| `PayeeType` | `string` | Optional | The type of payee (e.g., "Merchant", "Person"). |
| `Name` | `string` | Optional | The name of the payee (merchant or person). |
| `NickName` | `string` | Optional | An optional nickname for the payee. |
| `Address1` | `string` | Optional | The first line of the payee's address. |
| `Address2` | `string` | Optional | The second line of the payee's address (optional). |
| `City` | `string` | Optional | The city of the payee's address. |
| `State` | `string` | Optional | The state or province of the payee's address. |
| `ZipCode` | `string` | Optional | The ZIP or postal code of the payee's address. |
| `CountryCode` | `string` | Optional | The country code of the payee's address (e.g., "US"). |
| `Type` | `string` | Optional | The type of account associated with the payee, if applicable. |
| `AccountNumber` | `string` | Optional | The account number associated with the payee, if applicable. |
| `PhoneNumber` | `string` | Optional | The payee's phone number. |
| `Email` | `string` | Optional | The payee's email address. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "payeeIdentifier": "payeeIdentifier2",
  "payeeStatus": "payeeStatus0",
  "payeeType": "payeeType2",
  "name": "name2",
  "nickName": "nickName2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

