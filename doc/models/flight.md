
# Flight

## Structure

`Flight`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `flightDate` | `string \| undefined` | Optional | Date of the flight |
| `flightStatus` | [`FlightStatusEnum \| undefined`](../../doc/models/flight-status-enum.md) | Optional | Status of the flight |
| `departure` | [`AirportInfo \| undefined`](../../doc/models/airport-info.md) | Optional | - |
| `arrival` | [`AirportInfo \| undefined`](../../doc/models/airport-info.md) | Optional | - |
| `airline` | [`AirlineInfo \| undefined`](../../doc/models/airline-info.md) | Optional | - |
| `flight` | [`FlightInfo \| undefined`](../../doc/models/flight-info.md) | Optional | - |
| `aircraft` | [`AircraftInfo \| undefined`](../../doc/models/aircraft-info.md) | Optional | - |
| `live` | [`LiveInfo \| undefined`](../../doc/models/live-info.md) | Optional | - |

## Example (as JSON)

```json
{
  "flight_date": "2016-03-13T12:52:32.123Z",
  "flight_status": "scheduled",
  "departure": {
    "airport": "airport6",
    "timezone": "timezone0",
    "iata": "iata6",
    "icao": "icao4",
    "terminal": "terminal8"
  },
  "arrival": {
    "airport": "airport2",
    "timezone": "timezone6",
    "iata": "iata0",
    "icao": "icao0",
    "terminal": "terminal4"
  },
  "airline": {
    "name": "name2",
    "iata": "iata4",
    "icao": "icao4"
  }
}
```

