
# Departure

## Structure

`Departure`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `airport` | `string` | Required | - |
| `timezone` | `string` | Required | - |
| `iata` | `string` | Required | - |
| `icao` | `string` | Required | - |
| `terminal` | `string \| null` | Required | - |
| `gate` | `string \| null` | Required | - |
| `delay` | [`DepartureDelay \| null`](../../doc/models/containers/departure-delay.md) | Required | This is a container for one-of cases. |
| `scheduled` | `string` | Required | - |
| `estimated` | `string` | Required | - |
| `actual` | `string \| null` | Required | - |
| `estimatedRunway` | `string \| null` | Required | - |
| `actualRunway` | `string \| null` | Required | - |

## Example (as JSON)

```json
{
  "airport": "airport8",
  "timezone": "timezone8",
  "iata": "iata4",
  "icao": "icao4",
  "terminal": "terminal0",
  "gate": "gate2",
  "delay": "String5",
  "scheduled": "scheduled6",
  "estimated": "estimated8",
  "actual": "actual8",
  "estimated_runway": "estimated_runway8",
  "actual_runway": "actual_runway2"
}
```

