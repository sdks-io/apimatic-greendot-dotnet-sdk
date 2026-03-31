
# Create Customer Profile Global Fund Transfer Response Error Exception

Represents the response returned after creating a customer profile for global fund transfer operations.
Contains the unique customer token for future actions (such as linking cards or banks) and the status of the profile creation.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`CreateCustomerProfileGlobalFundTransferResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CustomerToken` | `string` | Optional | Unique token generated to identify the customer profile.<br>Used for subsequent operations such as linking cards or banks. |
| `Status` | `string` | Optional | The status of the customer profile after creation (e.g., Pending, Active, Suspended). |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "customerToken": "eb6c967d-765a-4b18-9a6e-d4eb4df69efa",
  "status": "Pending",
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    },
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

