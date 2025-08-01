# Flights

In order to look up real-time or historical information about one or multiple flights, you can use the Aviationstack's `flights` endpoint.

```ts
const flightsController = new FlightsController(client);
```

## Class Name

`FlightsController`

## Methods

* [Real Time](../../doc/controllers/flights.md#real-time)
* [Historical](../../doc/controllers/flights.md#historical)


# Real Time

The Flight endpoint is capable of tracking flights and retrieving flight status information in real-time.

```ts
async realTime(
  requestOptions?: RequestOptions
): Promise<ApiResponse<M200OKReamTime>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`M200OKReamTime`](../../doc/models/m200-ok-ream-time.md).

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await flightsController.realTime();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Historical

```ts
async historical(
  flightDate: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<M200OKHistorical>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `flightDate` | `string` | Query, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`M200OKHistorical`](../../doc/models/m200-ok-historical.md).

## Example Usage

```ts
const flightDate = '2023-12-11';

try {
  const { result, ...httpResponse } = await flightsController.historical(flightDate);
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

