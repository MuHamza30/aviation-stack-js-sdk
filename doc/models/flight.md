
# Flight

## Structure

`Flight`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `number` | `string` | Required | - |
| `iata` | `string \| null` | Required | - |
| `icao` | `string \| null` | Required | - |
| `codeshared` | [`FlightCodeshared \| null`](../../doc/models/containers/flight-codeshared.md) | Required | This is a container for one-of cases. |

## Example (as JSON)

```json
{
  "number": "number8",
  "iata": "iata2",
  "icao": "icao2",
  "codeshared": {
    "airline_name": "t'way air",
    "airline_iata": "tw",
    "airline_icao": "twb",
    "flight_number": "176",
    "flight_iata": "tw176",
    "flight_icao": "twb176"
  }
}
```

