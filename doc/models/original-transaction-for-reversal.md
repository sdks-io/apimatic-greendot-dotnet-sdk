
# Original Transaction for Reversal

Represents the original transaction details for a reversal operation.
Contains identifiers and timestamps for the original transaction.

## Structure

`OriginalTransactionForReversal`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MessageType` | `string` | Optional | The type of message for the original transaction. |
| `SystemTraceNumber` | `string` | Optional | The system trace number for the original transaction. |
| `LocalDateTime` | `string` | Optional | The local date and time of the original transaction. |
| `AcquirerId` | `string` | Optional | The acquirer identifier for the original transaction. |

## Example (as JSON)

```json
{
  "messageType": "messageType4",
  "systemTraceNumber": "systemTraceNumber0",
  "localDateTime": "localDateTime4",
  "acquirerId": "acquirerId6"
}
```

