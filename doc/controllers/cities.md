# Cities

Using `cities` endpoint, you can look up at destination cities.

```ts
const citiesController = new CitiesController(client);
```

## Class Name

`CitiesController`


# Get Cities

Retrieve city data

```ts
async getCities(
  limit?: number,
  offset?: number,
  countryCode?: string,
  cityName?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CityResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `limit` | `number \| undefined` | Query, Optional | Number of results to return<br><br>**Default**: `100` |
| `offset` | `number \| undefined` | Query, Optional | Number of results to skip<br><br>**Default**: `0` |
| `countryCode` | `string \| undefined` | Query, Optional | Country code |
| `cityName` | `string \| undefined` | Query, Optional | City name |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CityResponse`](../../doc/models/city-response.md).

## Example Usage

```ts
const limit = 100;

const offset = 0;

try {
  const { result, ...httpResponse } = await citiesController.getCities(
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

