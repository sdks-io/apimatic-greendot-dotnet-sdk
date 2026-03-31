
# E Gift Update Balance Request

Represents a request to update the balance of an eGift account.
Contains the account identifier, eGift ID, and the new balance value.
Used in API operations that require updating the balance of a specific eGift.

## Structure

`EGiftUpdateBalanceRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Balance` | `double?` | Optional | Gets or sets the new balance value to be set for the eGift.<br>Serialized as "balance" in the request payload. |

## Example (as JSON)

```json
{
  "balance": 89.46
}
```

