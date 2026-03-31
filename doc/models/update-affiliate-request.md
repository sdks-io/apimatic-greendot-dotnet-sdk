
# Update Affiliate Request

Represents a request to update affiliate information.
Contains affiliate details such as name, address, city, state, and zip code.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`UpdateAffiliateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AffiliateName` | `string` | Optional | The name of the affiliate to update. |
| `AddressLine1` | `string` | Optional | The first line of the affiliate's address. |
| `AddressLine2` | `string` | Optional | The second line of the affiliate's address. |
| `City` | `string` | Optional | The city where the affiliate is located. |
| `State` | `string` | Optional | The state where the affiliate is located. |
| `ZipCode` | `string` | Optional | The zip code of the affiliate's address. |

## Example (as JSON)

```json
{
  "affiliateName": "affiliateName0",
  "addressLine1": "addressLine18",
  "addressLine2": "addressLine26",
  "city": "city6",
  "state": "state2"
}
```

