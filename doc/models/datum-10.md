
# Datum 10

## Structure

`Datum10`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Required | - |
| `iataType` | `string` | Required | - |
| `airplaneId` | `string` | Required | - |
| `airlineIataCode` | `string` | Required | - |
| `iataCodeLong` | `string` | Required | - |
| `iataCodeShort` | `string` | Required | - |
| `airlineIcaoCode` | `string \| null` | Required | - |
| `constructionNumber` | `string` | Required | - |
| `deliveryDate` | `string \| null` | Required | - |
| `enginesCount` | `string` | Required | - |
| `enginesType` | `string` | Required | - |
| `firstFlightDate` | `string \| null` | Required | - |
| `icaoCodeHex` | `string` | Required | - |
| `lineNumber` | `string \| null` | Required | - |
| `modelCode` | `string` | Required | - |
| `registrationNumber` | `string` | Required | - |
| `testRegistrationNumber` | `string \| null` | Required | - |
| `planeAge` | `string \| null` | Required | - |
| `planeClass` | `string \| null` | Required | - |
| `modelName` | `string` | Required | - |
| `planeOwner` | `string \| null` | Required | - |
| `planeSeries` | `string \| null` | Required | - |
| `planeStatus` | `string` | Required | - |
| `productionLine` | `string` | Required | - |
| `registrationDate` | `string \| null` | Required | - |
| `rolloutDate` | `string \| null` | Required | - |

## Example (as JSON)

```json
{
  "id": "1069321",
  "iata_type": "B737-300",
  "airplane_id": "1",
  "airline_iata_code": "0B",
  "iata_code_long": "B733",
  "iata_code_short": "733",
  "airline_icao_code": "airline_icao_code8",
  "construction_number": "23653",
  "delivery_date": "1986-08-21T22:00:00.000Z",
  "engines_count": "2",
  "engines_type": "JET",
  "first_flight_date": "1986-08-02T22:00:00.000Z",
  "icao_code_hex": "4A0823",
  "line_number": "1260",
  "model_code": "B737-377",
  "registration_number": "YR-BAC",
  "test_registration_number": "test_registration_number4",
  "plane_age": "31",
  "plane_class": "plane_class0",
  "model_name": "737",
  "plane_owner": "Airwork Flight Operations Ltd",
  "plane_series": "377",
  "plane_status": "active",
  "production_line": "Boeing 737 Classic",
  "registration_date": "0000-00-00",
  "rollout_date": "rollout_date4"
}
```

