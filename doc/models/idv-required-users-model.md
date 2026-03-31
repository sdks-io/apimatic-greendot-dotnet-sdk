
# Idv Required Users Model

IDV Required Users Model – Represents a user who requires identity verification (IDV) for an account.
Used to provide details about users flagged for IDV, including their unique identifier, name, and primary account holder status.

## Structure

`IdvRequiredUsersModel`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Useridentifier` | `string` | Optional | The unique identifier of the user who requires identity verification.<br>Must be a valid GUID associated with the user. |
| `Firstname` | `string` | Optional | The first name of the user who requires identity verification. |
| `Lastname` | `string` | Optional | The last name of the user who requires identity verification. |
| `Isprimaryaccountholder` | `string` | Optional | Indicates whether the user is the primary account holder.<br>Expected values: "true" or "false" (as a string). |

## Example (as JSON)

```json
{
  "useridentifier": "useridentifier2",
  "firstname": "firstname4",
  "lastname": "lastname0",
  "isprimaryaccountholder": "isprimaryaccountholder8"
}
```

