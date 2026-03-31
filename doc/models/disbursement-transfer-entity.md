
# Disbursement Transfer Entity

Disbursement Transfer Entity – Represents an entity involved in a disbursement transaction, such as the source or destination of a transfer.
Used to provide entity details including name, unique identifier, and additional metadata for transaction tracking and auditing.

## Structure

`DisbursementTransferEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | The display name of the entity (e.g., account holder, merchant, or partner). |
| `Id` | `string` | Optional | The unique identifier for the entity (e.g., account ID, link ID, or external reference). |
| `Details` | [`List<StringKeyValuePair>`](../../doc/models/string-key-value-pair.md) | Optional | Additional details or metadata for the entity, represented as a list of string key-value pairs.<br>Used to store custom attributes or options relevant to the entity in the context of the transaction. |

## Example (as JSON)

```json
{
  "name": "name2",
  "id": "id2",
  "details": [
    {
      "key": "key0",
      "value": "value2"
    }
  ]
}
```

