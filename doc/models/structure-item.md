
# Structure Item

Represents a business structure (consumer profile type) item, including the type code, description, and allowed number of owners.
Used for business profile and lookup operations to identify the legal structure of a business.

## Structure

`StructureItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ConsumerProfileTypeCode` | `string` | Optional | The code representing the consumer profile type or business structure. |
| `Description` | `string` | Optional | The human-readable description of the business structure. |
| `NumberOfOwnersAllowed` | `int?` | Optional | The number of owners allowed for this business structure. |

## Example (as JSON)

```json
{
  "consumerProfileTypeCode": "consumerProfileTypeCode0",
  "description": "description8",
  "numberOfOwnersAllowed": 40
}
```

