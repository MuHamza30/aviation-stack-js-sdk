# Airlines

You can use the API's `airlines` endpoint to get data about airlines operating all over the world

```ts
const airlinesController = new AirlinesController(client);
```

## Class Name

`AirlinesController`


# Get Airlines

Retrieve airline data

```ts
async getAirlines(
  limit?: number,
  offset?: number,
  iataCode?: string,
  icaoCode?: string,
  countryCode?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AirlineResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `limit` | `number \| undefined` | Query, Optional | Number of results to return<br><br>**Default**: `100` |
| `offset` | `number \| undefined` | Query, Optional | Number of results to skip<br><br>**Default**: `0` |
| `iataCode` | `string \| undefined` | Query, Optional | IATA code of the airline |
| `icaoCode` | `string \| undefined` | Query, Optional | ICAO code of the airline |
| `countryCode` | `string \| undefined` | Query, Optional | Country code |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AirlineResponse`](../../doc/models/airline-response.md).

## Example Usage

```ts
const limit = 100;

const offset = 0;

try {
  const { result, ...httpResponse } = await airlinesController.getAirlines(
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

