
# Line

Represents a line item containing product and inventory information.

## Structure

`Line`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `LineType` | `string` | Required | Gets or sets the type of the line. |
| `ProductCode` | `string` | Required | Gets or sets the product code associated with the line. |
| `InventoryCode` | `string` | Required | Gets or sets the inventory code for the line. |
| `Quantity` | `int` | Required | Gets or sets the quantity for the line. |

## Example (as JSON)

```json
{
  "lineType": "lineType2",
  "productCode": "productCode8",
  "inventoryCode": "inventoryCode4",
  "quantity": 212
}
```

