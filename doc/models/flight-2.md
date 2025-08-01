
# Flight 2

## Structure

`Flight2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `number` | `string` | Required | - |
| `iata` | `string` | Required | - |
| `icao` | `string` | Required | - |
| `codeshared` | [`Flight2Codeshared \| null`](../../doc/models/containers/flight-2-codeshared.md) | Required | This is a container for one-of cases. |

## Example (as JSON)

```json
{
  "number": "number8",
  "iata": "iata2",
  "icao": "icao2",
  "codeshared": {
    "airline_name": "swiss",
    "airline_iata": "lx",
    "airline_icao": "swr",
    "flight_number": "41",
    "flight_iata": "lx41",
    "flight_icao": "swr41"
  }
}
```

