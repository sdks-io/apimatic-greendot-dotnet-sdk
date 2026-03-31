
# End Point

Represents the endpoint details for a transfer operation.
Contains the type of transfer endpoint (such as account, purse, or program funding source) and, if applicable, the account identifier.
Used to specify the source or destination in transfer workflows, except for ACH transfers with a bank account type.

## Structure

`EndPoint`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransferEndpointType` | `string` | Optional | The type of transfer endpoint (e.g., "account", "purse", "programFundingSource").<br>Required except for ACH transfers with a bank account type. |
| `AccountIdentifier` | `string` | Optional | Conditional: The unique identifier of the account, present if the endpoint type is "account". |

## Example (as JSON)

```json
{
  "transferEndpointType": "transferEndpointType2",
  "accountIdentifier": "accountIdentifier0"
}
```

