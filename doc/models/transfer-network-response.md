
# Transfer Network Response

Represents the network response details for a Green Dot Funds Transfer (GFT) operation.
Contains information about the payment processor and network status, including processor code, network status code, and a human-readable status description.
Used to provide additional context about the outcome of a transfer as reported by external payment networks or processors.

## Structure

`TransferNetworkResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProcessorCode` | `string` | Optional | The code returned by the payment processor for the transfer. |
| `NetworkStatusCode` | `string` | Optional | The status code returned by the payment network. |
| `NetworkStatusDescription` | `string` | Optional | A human-readable description of the network status. |

## Example (as JSON)

```json
{
  "processorCode": "processorCode2",
  "networkStatusCode": "networkStatusCode0",
  "networkStatusDescription": "networkStatusDescription2"
}
```

