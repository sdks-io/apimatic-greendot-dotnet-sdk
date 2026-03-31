
# Mrdc Target Endpoint

Represents the target endpoint for a Mobile Remote Deposit Capture (MRDC) transfer.
Specifies the account where the check funds will be deposited after a successful MRDC transaction.

## Structure

`MrdcTargetEndpoint`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier of the account that will receive the deposited check funds.<br>This should reference a valid Green Dot account eligible for MRDC deposits. |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier0"
}
```

