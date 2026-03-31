
# Set Partner Account Status Request

Represents a request to update the status and status reason of a partner account,
including notes, source, and cure information. Used for status transitions such as locking,
restricting, or normalizing an account, with detailed fraud or operational reasons.

## Structure

`SetPartnerAccountStatusRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Reason` | [`Reason?`](../../doc/models/reason.md) | Optional | The reason for the status change. Specifies the type of fraud, operational, or health reason.<br>See Gd.Bos.DataTransfer.Request.SetPartnerAccountStatusReason for allowed values. |
| `Status` | [`Status?`](../../doc/models/status.md) | Optional | The new status to be set for the account.<br>See Gd.Bos.DataTransfer.Request.SetPartnerAccountStatus for allowed values. |
| `Notes` | `string` | Optional | Required. Notes or comments explaining the reason for the status change. |
| `Source` | `string` | Optional | Optional. The source system or party initiating the status change (e.g., "Partner"). |
| `Cure` | `string` | Optional | Optional. The cure or remediation action associated with the status change, if applicable. |

## Example (as JSON)

```json
{
  "reason": "spendDown",
  "status": "restricted",
  "notes": "notes2",
  "source": "source8",
  "cure": "cure8"
}
```

