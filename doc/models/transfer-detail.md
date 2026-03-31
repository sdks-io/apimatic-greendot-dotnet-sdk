
# Transfer Detail

Represents the details of a transfer, including identifiers, status, initiator, amount, and user information.

## Structure

`TransferDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransferIdentifier` | `string` | Optional | The unique identifier for the transfer. |
| `AccountIdentifier` | `string` | Optional | The unique identifier of the account associated with the transfer. |
| `Initiator` | `string` | Optional | The initiator of the transfer (e.g., "user", "system", "partner"). |
| `TransferType` | `string` | Optional | The type of transfer (e.g., "ACH", "P2P", "internal"). |
| `IsSource` | `bool?` | Optional | Indicates whether the account is the source of the transfer (true) or the destination (false). |
| `TransferStatus` | `string` | Optional | The current status of the transfer (e.g., "pending", "completed", "onHold"). |
| `TransactionAmount` | `double?` | Optional | The amount of the transaction. |
| `MobilePhoneNumber` | `string` | Optional | The mobile phone number associated with the transfer, if applicable. |
| `FirstName` | `string` | Optional | The first name of the user associated with the transfer. |
| `LastName` | `string` | Optional | The last name of the user associated with the transfer. |
| `UserName` | `string` | Optional | The username of the user associated with the transfer. |
| `Memo` | `string` | Optional | An optional memo or note associated with the transfer. |

## Example (as JSON)

```json
{
  "transferIdentifier": "transferIdentifier2",
  "accountIdentifier": "accountIdentifier8",
  "initiator": "initiator0",
  "transferType": "transferType6",
  "isSource": false
}
```

