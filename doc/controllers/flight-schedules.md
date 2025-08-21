# Flight Schedules

```ts
const flightSchedulesController = new FlightSchedulesController(client);
```

## Class Name

`FlightSchedulesController`


# Get Flight Schedules

Retrieve flight schedule information for a specific airport

```ts
async getFlightSchedules(
  iataCode: string,
  type: TypeEnum,
  limit?: number,
  offset?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<FlightScheduleResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `iataCode` | `string` | Template, Required | [Required] The IATA code of the airport you'd like to request data from. Example: JFK,DXB. |
| `type` | [`TypeEnum`](../../doc/models/type-enum.md) | Template, Required | [Required] Airport schedule type. Available values: departure or arrival. |
| `limit` | `number \| undefined` | Query, Optional | Number of results to return<br><br>**Default**: `100` |
| `offset` | `number \| undefined` | Query, Optional | Number of results to skip<br><br>**Default**: `0` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`FlightScheduleResponse`](../../doc/models/flight-schedule-response.md).

## Example Usage

```ts
const iataCode = 'iata_code4';

const type = TypeEnum.Departure;

const limit = 100;

const offset = 0;

try {
  const { result, ...httpResponse } = await flightSchedulesController.getFlightSchedules(
    iataCode,
    type,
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

