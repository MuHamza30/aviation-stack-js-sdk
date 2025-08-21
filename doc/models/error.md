
# Error

## Structure

`Error`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `string \| undefined` | Optional | Error code |
| `message` | `string \| undefined` | Optional | Error message |
| `details` | `unknown \| undefined` | Optional | Additional error details |

## Example (as JSON)

```json
{
  "code": "code2",
  "message": "message4",
  "details": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

