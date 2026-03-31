
# Collection Account Status History

Represents a single entry in the collection account status history.
Contains the status, the date of the status change, and a description of the status.

## Structure

`CollectionAccountStatusHistory`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CollectionAccountStatus` | [`CollectionAccountStatus?`](../../doc/models/collection-account-status.md) | Optional | Gets or sets the status of the collection account at the time of the history entry. |
| `CollectionAccountStatusChangeDate` | `DateTime?` | Optional | Gets or sets the date and time when the collection account status was changed. |
| `CollectionAccountStatusDescription` | `string` | Optional | Gets or sets the description of the collection account status. |

## Example (as JSON)

```json
{
  "collectionAccountStatus": "Sent",
  "collectionAccountStatusChangeDate": "2016-03-13T12:52:32.123Z",
  "collectionAccountStatusDescription": "collectionAccountStatusDescription4"
}
```

