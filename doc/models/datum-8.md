
# Datum 8

## Structure

`Datum8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Required | - |
| `fleetAverageAge` | `string` | Required | - |
| `airlineId` | `string` | Required | - |
| `callsign` | `string` | Required | - |
| `hubCode` | `string \| null` | Required | - |
| `iataCode` | `string` | Required | - |
| `icaoCode` | `string` | Required | - |
| `countryIso2` | `string` | Required | - |
| `dateFounded` | `string \| null` | Required | - |
| `iataPrefixAccounting` | `string \| null` | Required | - |
| `airlineName` | `string` | Required | - |
| `countryName` | `string` | Required | - |
| `fleetSize` | `string` | Required | - |
| `status` | `string` | Required | - |
| `type` | `string \| null` | Required | - |

## Example (as JSON)

```json
{
  "id": "735456",
  "fleet_average_age": "10.9",
  "airline_id": "1",
  "callsign": "AMERICAN",
  "hub_code": "DFW",
  "iata_code": "AA",
  "icao_code": "AAL",
  "country_iso2": "US",
  "date_founded": "1934",
  "iata_prefix_accounting": "1",
  "airline_name": "American Airlines",
  "country_name": "United States",
  "fleet_size": "963",
  "status": "active",
  "type": "scheduled"
}
```

