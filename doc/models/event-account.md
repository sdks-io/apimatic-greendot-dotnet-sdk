
# Event Account

Represents an account event containing the account identifier and associated purses.

## Structure

`EventAccount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `Guid?` | Optional | Gets or sets the unique identifier for the account. |
| `Purses` | [`List<Purse>`](../../doc/models/purse.md) | Optional | Gets or sets the collection of purses associated with the account. |

## Example (as JSON)

```json
{
  "accountIdentifier": "00000e26-0000-0000-0000-000000000000",
  "purses": [
    {
      "purseIdentifier": "purseIdentifier2",
      "purseType": "purseType0",
      "purseDescription": "purseDescription2",
      "availableBalance": 134.24,
      "ledgerBalance": 70.12
    },
    {
      "purseIdentifier": "purseIdentifier2",
      "purseType": "purseType0",
      "purseDescription": "purseDescription2",
      "availableBalance": 134.24,
      "ledgerBalance": 70.12
    }
  ]
}
```

