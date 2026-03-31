
# One Pay Transaction Event Request

## Structure

`OnePayTransactionEventRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EventIdentifier` | `string` | Optional | - |
| `EventDateTime` | `DateTime?` | Optional | - |
| `Channel` | `string` | Optional | - |
| `TransactionAmount` | `double?` | Optional | - |
| `AccountIdentifier` | `string` | Optional | - |
| `PaymentInstrumentIdentifier` | `Guid?` | Optional | - |

## Example (as JSON)

```json
{
  "eventIdentifier": "eventIdentifier2",
  "eventDateTime": "2016-03-13T12:52:32.123Z",
  "channel": "channel4",
  "transactionAmount": 192.88,
  "accountIdentifier": "accountIdentifier2"
}
```

