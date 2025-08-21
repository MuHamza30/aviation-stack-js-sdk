# Flight Future Schedules

```ts
const flightFutureSchedulesController = new FlightFutureSchedulesController(client);
```

## Class Name

`FlightFutureSchedulesController`


# Get Future Flight Schedules

Retrieve future flight schedule information for a specific airport and date

```ts
async getFutureFlightSchedules(
  iataCode: string,
  type: TypeEnum,
  date: string,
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
| `date` | `string` | Template, Required | [Required] Filter your results by providing a flight date in the format YYYY-MM-DD. |
| `limit` | `number \| undefined` | Query, Optional | Number of results to return<br><br>**Default**: `100` |
| `offset` | `number \| undefined` | Query, Optional | Number of results to skip<br><br>**Default**: `0` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`FlightScheduleResponse`](../../doc/models/flight-schedule-response.md).

## Example Usage

```ts
const iataCode = 'iata_code4';

const type = TypeEnum.Departure;

const date = '2016-03-13T12:52:32.123Z';

const limit = 100;

const offset = 0;

try {
  const { result, ...httpResponse } = await flightFutureSchedulesController.getFutureFlightSchedules(
    iataCode,
    type,
    date,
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

