
# Pmt

Represents a product material type entry for a program, including the program code, material type, and default flag.

## Structure

`Pmt`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Programcode` | `string` | Optional | The program code associated with this product material type. |
| `Productmaterialtype` | `string` | Optional | The product material type (e.g., "plastic", "virtual") for the program. |
| `Isdefault` | `bool?` | Optional | Indicates whether this product material type is the default for the program. |

## Example (as JSON)

```json
{
  "programcode": "programcode2",
  "productmaterialtype": "productmaterialtype2",
  "isdefault": false
}
```

