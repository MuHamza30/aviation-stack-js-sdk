
# Departure 2

## Structure

`Departure2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `airport` | `string \| null` | Required | - |
| `timezone` | `string \| null` | Required | - |
| `iata` | `string` | Required | - |
| `icao` | `string` | Required | - |
| `terminal` | `string \| null` | Required | - |
| `gate` | `string \| null` | Required | - |
| `delay` | [`Departure2Delay \| null`](../../doc/models/containers/departure-2-delay.md) | Required | This is a container for one-of cases. |
| `scheduled` | `string` | Required | - |
| `estimated` | `string` | Required | - |
| `actual` | `string \| null` | Required | - |
| `estimatedRunway` | `string \| null` | Required | - |
| `actualRunway` | `string \| null` | Required | - |

## Example (as JSON)

```json
{
  "airport": "airport2",
  "timezone": "timezone4",
  "iata": "iata0",
  "icao": "icao0",
  "terminal": "terminal4",
  "gate": "gate8",
  "delay": "String9",
  "scheduled": "scheduled2",
  "estimated": "estimated2",
  "actual": "actual2",
  "estimated_runway": "estimated_runway2",
  "actual_runway": "actual_runway8"
}
```

