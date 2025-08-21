
# Pagination

## Structure

`Pagination`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `limit` | `number` | Required | Number of results per page |
| `offset` | `number` | Required | Number of results skipped |
| `count` | `number` | Required | Total number of results |
| `total` | `number` | Required | Total number of available results |

## Example (as JSON)

```json
{
  "limit": 66,
  "offset": 162,
  "count": 210,
  "total": 160
}
```

