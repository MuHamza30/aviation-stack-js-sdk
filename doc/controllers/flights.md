# Flights

In order to look up real-time or historical information about one or multiple flights, you can use the Aviationstack's `flights` endpoint.

```ts
const flightsController = new FlightsController(client);
```

## Class Name

`FlightsController`


# Get Flights

Retrieve real-time and historical flight data

```ts
async getFlights(
  limit?: number,
  offset?: number,
  flightIata?: string,
  flightIcao?: string,
  airlineIata?: string,
  airlineIcao?: string,
  flightNumber?: string,
  depIata?: string,
  depIcao?: string,
  arrIata?: string,
  arrIcao?: string,
  flightStatus?: FlightStatus2Enum,
  date?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<FlightResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `limit` | `number \| undefined` | Query, Optional | Number of results to return (max 1000)<br><br>**Default**: `100` |
| `offset` | `number \| undefined` | Query, Optional | Number of results to skip<br><br>**Default**: `0` |
| `flightIata` | `string \| undefined` | Query, Optional | IATA code of the flight |
| `flightIcao` | `string \| undefined` | Query, Optional | ICAO code of the flight |
| `airlineIata` | `string \| undefined` | Query, Optional | IATA code of the airline |
| `airlineIcao` | `string \| undefined` | Query, Optional | ICAO code of the airline |
| `flightNumber` | `string \| undefined` | Query, Optional | Flight number |
| `depIata` | `string \| undefined` | Query, Optional | IATA code of departure airport |
| `depIcao` | `string \| undefined` | Query, Optional | ICAO code of departure airport |
| `arrIata` | `string \| undefined` | Query, Optional | IATA code of arrival airport |
| `arrIcao` | `string \| undefined` | Query, Optional | ICAO code of arrival airport |
| `flightStatus` | [`FlightStatus2Enum \| undefined`](../../doc/models/flight-status-2-enum.md) | Query, Optional | Status of the flight |
| `date` | `string \| undefined` | Query, Optional | Date in YYYY-MM-DD format |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`FlightResponse`](../../doc/models/flight-response.md).

## Example Usage

```ts
const limit = 100;

const offset = 0;

try {
  const { result, ...httpResponse } = await flightsController.getFlights(
    limit,
    offset
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad request | [`ErrorResponseError`](../../doc/models/error-response-error.md) |
| 401 | Unauthorized | [`ErrorResponseError`](../../doc/models/error-response-error.md) |
| 429 | Rate limit exceeded | [`ErrorResponseError`](../../doc/models/error-response-error.md) |

