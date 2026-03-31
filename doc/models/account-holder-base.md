
# Account Holder Base

Base class for account holder information.
Contains the user profile and the unique identifier for the account holder.

## Structure

`AccountHolderBase`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `User` | [`User`](../../doc/models/user.md) | Optional | Represents user profile information associated with an account holder.<br>Contains personal details, identity information, account status, and KYC (Know Your Customer) state data.<br>Used to provide a comprehensive view of the user's identity, preferences, and compliance status within the system. |
| `AccountHolderIdentifier` | `string` | Optional | The unique identifier for the account holder. |

## Example (as JSON)

```json
{
  "user": {
    "firstName": "firstName4",
    "lastName": "lastName4",
    "dobStatus": "dobStatus2",
    "last4Identity": "last4Identity0",
    "identityType": "identityType4"
  },
  "accountHolderIdentifier": "accountHolderIdentifier4"
}
```

