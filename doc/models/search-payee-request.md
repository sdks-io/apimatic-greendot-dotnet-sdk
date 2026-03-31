
# Search Payee Request

Search Payee Request – Represents the data required to search for a payee in the payee directory by name.
Used to request a list of payees matching the provided name for a specific account.

## Structure

`SearchPayeeRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier of the account for which to search payees.<br>Must be a valid GUID. |
| `Name` | `string` | Optional | The name or partial name of the payee to search for.<br>Must be between 3 and 32 characters. |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier4",
  "name": "name2"
}
```

