
# Business Address Data Model

Represents the business address details for a business account.

## Structure

`BusinessAddressDataModel`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AddressLineone` | `string` | Optional | The first line of the business address. |
| `AddressLinetwo` | `string` | Optional | The second line of the business address (optional). |
| `City` | `string` | Optional | The city where the business is located. |
| `State` | `string` | Optional | The state or province where the business is located. |
| `Zip` | `string` | Optional | The ZIP or postal code for the business address. |
| `PhoneNumber` | `string` | Optional | The business's phone number. |

## Example (as JSON)

```json
{
  "addressLineone": "addressLineone8",
  "addressLinetwo": "addressLinetwo2",
  "city": "city8",
  "state": "state4",
  "zip": "zip2"
}
```

