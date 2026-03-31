
# Instant Issue

Represents instant card issuance details for an account, including the mapping identifier and type.
Used to specify instant issue configuration during account enrollment or card issuance.

## Structure

`InstantIssue`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MappingIdentifier` | `string` | Optional | The unique mapping identifier used to associate the instant issue request with a specific configuration or location. |
| `Type` | [`Type1?`](../../doc/models/type-1.md) | Optional | The type of mapping for instant issue, such as CBS or CBSDM.<br>See Gd.Bos.DataTransfer.Request.MappingTypes for possible values. |

## Example (as JSON)

```json
{
  "mappingIdentifier": "mappingIdentifier8",
  "type": 0
}
```

