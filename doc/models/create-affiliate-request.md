
# Create Affiliate Request

Represents a request to create a new affiliate.
Contains affiliate details such as name and address information.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`CreateAffiliateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AffiliateName` | `string` | Optional | The name of the affiliate to be created. |
| `AddressLine1` | `string` | Optional | The first line of the affiliate's address. |
| `AddressLine2` | `string` | Optional | The second line of the affiliate's address (optional). |
| `City` | `string` | Optional | The city where the affiliate is located. |
| `State` | `string` | Optional | The state where the affiliate is located. |
| `ZipCode` | `string` | Optional | The ZIP code of the affiliate's address. |

## Example (as JSON)

```json
{
  "affiliateName": "affiliateName2",
  "addressLine1": "addressLine10",
  "addressLine2": "addressLine28",
  "city": "city8",
  "state": "state4"
}
```

