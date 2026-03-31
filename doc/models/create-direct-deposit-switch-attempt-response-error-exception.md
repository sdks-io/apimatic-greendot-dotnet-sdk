
# Create Direct Deposit Switch Attempt Response Error Exception

Represents the response returned after attempting to initiate a direct deposit switch.
Contains vendor and switch identifiers, as well as the vendor name.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`CreateDirectDepositSwitchAttemptResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `VendorToken` | `string` | Optional | The token provided by the vendor for tracking or authorizing the direct deposit switch attempt. |
| `SwitchId` | `string` | Optional | The unique identifier for the direct deposit switch attempt. |
| `VendorName` | `string` | Optional | The name of the vendor handling the direct deposit switch process. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "vendorToken": "vendorToken8",
  "switchId": "switchId4",
  "vendorName": "vendorName6",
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

