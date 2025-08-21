# Routes

The aviationstack API `routes` endpoint is capable of providing data about airline routes, updated every 24 hours.

```ts
const routesController = new RoutesController(client);
```

## Class Name

`RoutesController`


# Get Routes

Retrieve airline route information

```ts
async getRoutes(
  limit?: number,
  offset?: number,
  airlineIata?: string,
  airlineIcao?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<RouteResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `limit` | `number \| undefined` | Query, Optional | Number of results to return<br><br>**Default**: `100` |
| `offset` | `number \| undefined` | Query, Optional | Number of results to skip<br><br>**Default**: `0` |
| `airlineIata` | `string \| undefined` | Query, Optional | IATA code of the airline |
| `airlineIcao` | `string \| undefined` | Query, Optional | ICAO code of the airline |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`RouteResponse`](../../doc/models/route-response.md).

## Example Usage

```ts
const limit = 100;

const offset = 0;

try {
  const { result, ...httpResponse } = await routesController.getRoutes(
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

