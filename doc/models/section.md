
# Section

Represents a section within a template, containing metadata such as tier, title, description, template identifier, and active status.

## Structure

`Section`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Tier` | `int?` | Optional | Gets or sets the tier of the section, indicating its hierarchical level. |
| `Title` | `string` | Optional | Gets or sets the title of the section. |
| `Description` | `string` | Optional | Gets or sets the description of the section. |
| `TemplateId` | `string` | Optional | Gets or sets the unique identifier of the template associated with this section. |
| `IsActive` | `bool?` | Optional | Gets or sets a value indicating whether the section is active. |

## Example (as JSON)

```json
{
  "tier": 186,
  "title": "title0",
  "description": "description4",
  "templateId": "templateId4",
  "isActive": false
}
```

