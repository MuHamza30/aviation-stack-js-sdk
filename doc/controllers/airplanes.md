# Airplanes

Using `airplanes` endpoint, you can get the information about Airplanes like Registration number, Production line, etc.

```ts
const airplanesController = new AirplanesController(client);
```

## Class Name

`AirplanesController`


# Get Airplanes

Retrieve airplane data

```ts
async getAirplanes(
  limit?: number,
  offset?: number,
  iataTypeCode?: string,
  registrationNumber?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AirplaneResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `limit` | `number \| undefined` | Query, Optional | Number of results to return<br><br>**Default**: `100` |
| `offset` | `number \| undefined` | Query, Optional | Number of results to skip<br><br>**Default**: `0` |
| `iataTypeCode` | `string \| undefined` | Query, Optional | IATA type code |
| `registrationNumber` | `string \| undefined` | Query, Optional | Aircraft registration number |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AirplaneResponse`](../../doc/models/airplane-response.md).

## Example Usage

```ts
const limit = 100;

const offset = 0;

try {
  const { result, ...httpResponse } = await airplanesController.getAirplanes(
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

