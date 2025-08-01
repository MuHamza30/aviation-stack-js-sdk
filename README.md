
# Getting Started with Aviationstack

## Introduction

### Quick Start Guide

#### Step 1: Your API Access Key

To get started quickly, you need to fork the Aviationstack Postman Collection. Simply click the button below to fork it.

[<img src="https://run.pstmn.io/button.svg">](https://god.gw.postman.com/run-collection/10131015-72ee0d35-018e-4370-a2b6-a66d3ebd5b5a?action=collection/fork)

##### Step 2: Get your API Access Key

1. Go to the [Aviationstack](https://aviationstack.com/) website and choose the right subscription plan for your particular project.
2. Get your personal API Access Key on the [Dashboard](https://aviationstack.com/dashboard) to authenticate with the API. Keep it safe! You can reset it at any time in your Account Dashboard.

#### Step 3: Make your first API call

Aviationstack Postman collection contains all the endpoints supported by Aviationstack API.

1. Flights
2. Routes
3. Airports
4. Airlines
5. Airplanes
6. Aircraft Types
7. Taxes
8. Cities
9. Countries
10. Flights Schedules
11. Flights Future Schedules

## Install the Package

Run the following command from your project directory to install the package from npm:

```bash
npm install aviation-stack-sdk@1.0.0
```

For additional package details, see the [Npm page for the aviation-stack-sdk@1.0.0 npm](https://www.npmjs.com/package/aviation-stack-sdk/v/1.0.0).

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

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/MuHamza30/aviation-stack-js-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | `Environment` | The API environment. <br> **Default: `Environment.Production`** |
| timeout | `number` | Timeout for API calls.<br>*Default*: `0` |
| httpClientOptions | [`Partial<HttpClientOptions>`](https://www.github.com/MuHamza30/aviation-stack-js-sdk/tree/1.0.0/doc/http-client-options.md) | Stable configurable http client options. |
| unstableHttpClientOptions | `any` | Unstable configurable http client options. |
| customQueryAuthenticationCredentials | [`CustomQueryAuthenticationCredentials`](https://www.github.com/MuHamza30/aviation-stack-js-sdk/tree/1.0.0/doc/auth/custom-query-parameter.md) | The credential object for customQueryAuthentication |

The API client can be initialized as follows:

```ts
import { Client, Environment } from 'aviation-stack-sdk';

const client = new Client({
  customQueryAuthenticationCredentials: {
    'access_key': 'access_key'
  },
  timeout: 0,
  environment: Environment.Production,
});
```

## Authorization

This API uses the following authentication schemes.

* [`apiKey (Custom Query Parameter)`](https://www.github.com/MuHamza30/aviation-stack-js-sdk/tree/1.0.0/doc/auth/custom-query-parameter.md)

## List of APIs

* [Aircraft Types](https://www.github.com/MuHamza30/aviation-stack-js-sdk/tree/1.0.0/doc/controllers/aircraft-types.md)
* [Flight Schedules](https://www.github.com/MuHamza30/aviation-stack-js-sdk/tree/1.0.0/doc/controllers/flight-schedules.md)
* [Flight Future Schedules](https://www.github.com/MuHamza30/aviation-stack-js-sdk/tree/1.0.0/doc/controllers/flight-future-schedules.md)
* [Flights](https://www.github.com/MuHamza30/aviation-stack-js-sdk/tree/1.0.0/doc/controllers/flights.md)
* [Routes](https://www.github.com/MuHamza30/aviation-stack-js-sdk/tree/1.0.0/doc/controllers/routes.md)
* [Airports](https://www.github.com/MuHamza30/aviation-stack-js-sdk/tree/1.0.0/doc/controllers/airports.md)
* [Airlines](https://www.github.com/MuHamza30/aviation-stack-js-sdk/tree/1.0.0/doc/controllers/airlines.md)
* [Airplanes](https://www.github.com/MuHamza30/aviation-stack-js-sdk/tree/1.0.0/doc/controllers/airplanes.md)
* [Taxes](https://www.github.com/MuHamza30/aviation-stack-js-sdk/tree/1.0.0/doc/controllers/taxes.md)
* [Cities](https://www.github.com/MuHamza30/aviation-stack-js-sdk/tree/1.0.0/doc/controllers/cities.md)
* [Countries](https://www.github.com/MuHamza30/aviation-stack-js-sdk/tree/1.0.0/doc/controllers/countries.md)

## SDK Infrastructure

### Configuration

* [HttpClientOptions](https://www.github.com/MuHamza30/aviation-stack-js-sdk/tree/1.0.0/doc/http-client-options.md)
* [RetryConfiguration](https://www.github.com/MuHamza30/aviation-stack-js-sdk/tree/1.0.0/doc/retry-configuration.md)
* [ProxySettings](https://www.github.com/MuHamza30/aviation-stack-js-sdk/tree/1.0.0/doc/proxy-settings.md)

### HTTP

* [HttpRequest](https://www.github.com/MuHamza30/aviation-stack-js-sdk/tree/1.0.0/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/MuHamza30/aviation-stack-js-sdk/tree/1.0.0/doc/api-response.md)
* [ApiError](https://www.github.com/MuHamza30/aviation-stack-js-sdk/tree/1.0.0/doc/api-error.md)

