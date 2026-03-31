
# Mrdc Partial Target Endpoint

Represents the target endpoint details for a partial MRDC (Mobile Remote Deposit Capture) transfer operation.
Contains the destination account identifier for the check deposit transaction.
Used to specify where the funds from a check deposit should be credited, supporting posting and reconciliation workflows.

## Structure

`MrdcPartialTargetEndpoint`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier of the account to which the check deposit will be credited. |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier6"
}
```

