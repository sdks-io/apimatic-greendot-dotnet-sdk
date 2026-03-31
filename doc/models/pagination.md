
# Pagination

Contains pagination information for paginated API responses.

## Structure

`Pagination`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Offset` | `int?` | Optional | The zero-based index of the first item returned in the current page. |
| `Limit` | `int?` | Optional | The maximum number of items that can be returned in a single page. |
| `FirstPage` | `bool?` | Optional | Indicates whether the current page is the first page in the result set. |
| `LastPage` | `bool?` | Optional | Indicates whether the current page is the last page in the result set. |

## Example (as JSON)

```json
{
  "offset": 162,
  "limit": 66,
  "firstPage": false,
  "lastPage": false
}
```

