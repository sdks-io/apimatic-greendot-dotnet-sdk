
# Direct Deposit Information

Represents the direct deposit information for an account.
Contains the account number and routing number required to receive ACH direct deposits.
Used to provide customers and partners with the necessary banking details for setting up direct deposit transactions.

## Structure

`DirectDepositInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountNumber` | `string` | Optional | The account number used for receiving direct deposits via ACH. |
| `RoutingNumber` | `string` | Optional | The routing number of the financial institution for ACH direct deposits. |

## Example (as JSON)

```json
{
  "accountNumber": "accountNumber4",
  "routingNumber": "routingNumber0"
}
```

