
# Industry Item

Represents a business industry item, including the industry code and a human-readable description.
Used for business profile and lookup operations to identify the industry classification of a business.

## Structure

`IndustryItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BusinessIndustryCode` | `string` | Optional | The code representing the business industry (e.g., NAICS or custom industry code). |
| `Description` | `string` | Optional | The human-readable description of the business industry. |

## Example (as JSON)

```json
{
  "businessIndustryCode": "businessIndustryCode8",
  "description": "description6"
}
```

