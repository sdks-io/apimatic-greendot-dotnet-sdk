
# Role Item

Represents a consumer profile role item, including the role code, description, and associated profile type codes.
Used for business profile and lookup operations to identify the roles available for different business structures.

## Structure

`RoleItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ConsumerProfileRoleCode` | `string` | Optional | The code representing the consumer profile role (e.g., "OWNER", "ADMIN"). |
| `Description` | `string` | Optional | The human-readable description of the consumer profile role. |
| `ConsumerProfileTypeCodes` | `List<string>` | Optional | The list of consumer profile type codes (business structures) that this role is associated with. |

## Example (as JSON)

```json
{
  "consumerProfileRoleCode": "consumerProfileRoleCode0",
  "description": "description6",
  "consumerProfileTypeCodes": [
    "consumerProfileTypeCodes2",
    "consumerProfileTypeCodes1",
    "consumerProfileTypeCodes0"
  ]
}
```

