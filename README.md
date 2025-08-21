
# Getting Started with Aviationstack

## Introduction

AviationStack API provides real-time and historical aviation data including flights, airports, airlines, and more.
This API allows you to access comprehensive aviation information for various use cases.

## Install the Package

Run the following command from your project directory to install the package from npm:

```bash
npm install aviationstack-serversdk@1.0.0
```

For additional package details, see the [Npm page for the aviationstack-serversdk@1.0.0 npm](https://www.npmjs.com/package/aviationstack-serversdk/v/1.0.0).

## Test the SDK

To validate the functionality of this SDK, you can execute all tests located in the `test` directory. This SDK utilizes `Jest` as both the testing framework and test runner.

To run the tests, navigate to the root directory of the SDK and execute the following command:

```bash
npm run test
```

Or you can also run tests with coverage report:

```bash
npm run test:coverage
```

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/MuHamza30/aviation-Stack-js-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| timeout | `number` | Timeout for API calls.<br>*Default*: `0` |
| httpClientOptions | [`Partial<HttpClientOptions>`](https://www.github.com/MuHamza30/aviation-Stack-js-sdk/tree/1.0.0/doc/http-client-options.md) | Stable configurable http client options. |
| unstableHttpClientOptions | `any` | Unstable configurable http client options. |
| customQueryAuthenticationCredentials | [`CustomQueryAuthenticationCredentials`](https://www.github.com/MuHamza30/aviation-Stack-js-sdk/tree/1.0.0/doc/auth/custom-query-parameter.md) | The credential object for customQueryAuthentication |

The API client can be initialized as follows:

```ts
import { Client } from 'aviationstack-serversdk';

const client = new Client({
  customQueryAuthenticationCredentials: {
    'access_key': 'access_key'
  },
  timeout: 0,
});
```

## Authorization

This API uses the following authentication schemes.

* [`ApiKeyAuth (Custom Query Parameter)`](https://www.github.com/MuHamza30/aviation-Stack-js-sdk/tree/1.0.0/doc/auth/custom-query-parameter.md)

## List of APIs

* [Aircraft Types](https://www.github.com/MuHamza30/aviation-Stack-js-sdk/tree/1.0.0/doc/controllers/aircraft-types.md)
* [Flight Schedules](https://www.github.com/MuHamza30/aviation-Stack-js-sdk/tree/1.0.0/doc/controllers/flight-schedules.md)
* [Flight Future Schedules](https://www.github.com/MuHamza30/aviation-Stack-js-sdk/tree/1.0.0/doc/controllers/flight-future-schedules.md)
* [Flights](https://www.github.com/MuHamza30/aviation-Stack-js-sdk/tree/1.0.0/doc/controllers/flights.md)
* [Routes](https://www.github.com/MuHamza30/aviation-Stack-js-sdk/tree/1.0.0/doc/controllers/routes.md)
* [Airports](https://www.github.com/MuHamza30/aviation-Stack-js-sdk/tree/1.0.0/doc/controllers/airports.md)
* [Airlines](https://www.github.com/MuHamza30/aviation-Stack-js-sdk/tree/1.0.0/doc/controllers/airlines.md)
* [Airplanes](https://www.github.com/MuHamza30/aviation-Stack-js-sdk/tree/1.0.0/doc/controllers/airplanes.md)
* [Taxes](https://www.github.com/MuHamza30/aviation-Stack-js-sdk/tree/1.0.0/doc/controllers/taxes.md)
* [Cities](https://www.github.com/MuHamza30/aviation-Stack-js-sdk/tree/1.0.0/doc/controllers/cities.md)
* [Countries](https://www.github.com/MuHamza30/aviation-Stack-js-sdk/tree/1.0.0/doc/controllers/countries.md)

## SDK Infrastructure

### Configuration

* [HttpClientOptions](https://www.github.com/MuHamza30/aviation-Stack-js-sdk/tree/1.0.0/doc/http-client-options.md)
* [RetryConfiguration](https://www.github.com/MuHamza30/aviation-Stack-js-sdk/tree/1.0.0/doc/retry-configuration.md)
* [ProxySettings](https://www.github.com/MuHamza30/aviation-Stack-js-sdk/tree/1.0.0/doc/proxy-settings.md)

### HTTP

* [HttpRequest](https://www.github.com/MuHamza30/aviation-Stack-js-sdk/tree/1.0.0/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/MuHamza30/aviation-Stack-js-sdk/tree/1.0.0/doc/api-response.md)
* [ApiError](https://www.github.com/MuHamza30/aviation-Stack-js-sdk/tree/1.0.0/doc/api-error.md)

