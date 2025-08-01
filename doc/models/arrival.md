
# Arrival

## Structure

`Arrival`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `airport` | `string \| null` | Required | - |
| `timezone` | `string \| null` | Required | - |
| `iata` | `string` | Required | - |
| `icao` | `string` | Required | - |
| `terminal` | `string \| null` | Required | - |
| `gate` | `string \| null` | Required | - |
| `baggage` | `string \| null` | Required | - |
| `delay` | `string \| null` | Required | - |
| `scheduled` | `string` | Required | - |
| `estimated` | `string` | Required | - |
| `actual` | `string \| null` | Required | - |
| `estimatedRunway` | `string \| null` | Required | - |
| `actualRunway` | `string \| null` | Required | - |

## Example (as JSON)

```json
{
  "airport": "Shanghai Pudong International",
  "timezone": "Asia/Shanghai",
  "iata": "PVG",
  "icao": "ZSPD",
  "terminal": "2",
  "gate": "gate0",
  "baggage": "baggage6",
  "delay": "delay6",
  "scheduled": "2024-08-17T05:00:00+00:00",
  "estimated": "2024-08-17T05:00:00+00:00",
  "actual": "actual0",
  "estimated_runway": "estimated_runway0",
  "actual_runway": "actual_runway0"
}
```

