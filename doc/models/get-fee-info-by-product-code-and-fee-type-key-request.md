
# Get Fee Info by Product Code and Fee Type Key Request

Represents a request to retrieve fee information for a specific product and fee type.
Contains the product code and fee type key used to query fee details.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`GetFeeInfoByProductCodeAndFeeTypeKeyRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProductCode` | `string` | Optional | The code identifying the product for which fee information is requested. |
| `FeeTypeKey` | `int?` | Optional | The unique key identifying the fee type to query. |

## Example (as JSON)

```json
{
  "productCode": "productCode8",
  "feeTypeKey": 22
}
```

