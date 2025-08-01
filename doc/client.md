
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | `Environment` | The API environment. <br> **Default: `Environment.Production`** |
| timeout | `number` | Timeout for API calls.<br>*Default*: `0` |
| httpClientOptions | [`Partial<HttpClientOptions>`](../doc/http-client-options.md) | Stable configurable http client options. |
| unstableHttpClientOptions | `any` | Unstable configurable http client options. |
| customQueryAuthenticationCredentials | [`CustomQueryAuthenticationCredentials`](auth/custom-query-parameter.md) | The credential object for customQueryAuthentication |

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

## Aviationstack Client

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

## Controllers

| Name | Description |
|  --- | --- |
| flights | Gets FlightsController |
| routes | Gets RoutesController |
| airports | Gets AirportsController |
| airlines | Gets AirlinesController |
| airplanes | Gets AirplanesController |
| aircraftTypes | Gets AircraftTypesController |
| taxes | Gets TaxesController |
| cities | Gets CitiesController |
| countries | Gets CountriesController |
| flightSchedules | Gets FlightSchedulesController |
| flightFutureSchedules | Gets FlightFutureSchedulesController |

