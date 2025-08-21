
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| timeout | `number` | Timeout for API calls.<br>*Default*: `0` |
| httpClientOptions | [`Partial<HttpClientOptions>`](../doc/http-client-options.md) | Stable configurable http client options. |
| unstableHttpClientOptions | `any` | Unstable configurable http client options. |
| customQueryAuthenticationCredentials | [`CustomQueryAuthenticationCredentials`](auth/custom-query-parameter.md) | The credential object for customQueryAuthentication |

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

