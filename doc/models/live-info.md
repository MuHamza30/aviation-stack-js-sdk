
# Live Info

## Structure

`LiveInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `updated` | `string \| undefined` | Optional | Last update time |
| `latitude` | `number \| undefined` | Optional | Current latitude |
| `longitude` | `number \| undefined` | Optional | Current longitude |
| `altitude` | `number \| undefined` | Optional | Current altitude |
| `direction` | `number \| undefined` | Optional | Current direction |
| `speedHorizontal` | `number \| undefined` | Optional | Horizontal speed |
| `speedVertical` | `number \| undefined` | Optional | Vertical speed |
| `isGround` | `boolean \| undefined` | Optional | Whether aircraft is on ground |

## Example (as JSON)

```json
{
  "updated": "2016-03-13T12:52:32.123Z",
  "latitude": 51.58,
  "longitude": 49.38,
  "altitude": 168.94,
  "direction": 193.8
}
```

