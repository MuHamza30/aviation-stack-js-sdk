# Flight Schedules

```ts
const flightSchedulesController = new FlightSchedulesController(client);
```

## Class Name

`FlightSchedulesController`


# Flight Schedules

```ts
async flightSchedules(
  iataCode: string,
  type: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<M200OKFlightSchedules>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `iataCode` | `string` | Query, Required | [Required] The IATA code of the airport you'd like to request data from. Example: JFK,DXB. |
| `type` | `string` | Query, Required | [Required] Airport schedule type. Available values: departure or arrival. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`M200OKFlightSchedules`](../../doc/models/m200-ok-flight-schedules.md).

## Example Usage

```ts
const iataCode = 'JFK';

const type = 'departure';

try {
  const { result, ...httpResponse } = await flightSchedulesController.flightSchedules(
    iataCode,
    type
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

