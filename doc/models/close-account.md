
# Close Account

Contains details about the closed account after a close operation.

## Structure

`CloseAccount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Optional | The final status of the account after closure (e.g., "restricted", "closed"). |
| `StatusReason` | `string` | Optional | The reason for the account's final status (e.g., "customerInitiatedSpendDown"). |
| `KycPendingGate` | `string` | Optional | The name or code of any pending KYC gate, or "none" if no gates are pending. |

## Example (as JSON)

```json
{
  "status": "status0",
  "statusReason": "statusReason8",
  "kycPendingGate": "kycPendingGate4"
}
```

