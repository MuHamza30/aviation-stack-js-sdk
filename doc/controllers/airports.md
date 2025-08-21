# Airports

To get data about Airports across the globe, you can use the API's `airports` endpoint.

```ts
const airportsController = new AirportsController(client);
```

## Class Name

`AirportsController`


# Get Airports

Retrieve airport data

```ts
async getAirports(
  limit?: number,
  offset?: number,
  iataCode?: string,
  icaoCode?: string,
  countryCode?: string,
  cityName?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AirportResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `limit` | `number \| undefined` | Query, Optional | Number of results to return<br><br>**Default**: `100` |
| `offset` | `number \| undefined` | Query, Optional | Number of results to skip<br><br>**Default**: `0` |
| `iataCode` | `string \| undefined` | Query, Optional | IATA code of the airport |
| `icaoCode` | `string \| undefined` | Query, Optional | ICAO code of the airport |
| `countryCode` | `string \| undefined` | Query, Optional | Country code |
| `cityName` | `string \| undefined` | Query, Optional | City name |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AirportResponse`](../../doc/models/airport-response.md).

## Example Usage

```ts
const limit = 100;

const offset = 0;

try {
  const { result, ...httpResponse } = await airportsController.getAirports(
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

