# Taxes

Using `taxes` endpoint, you can get the data about different aviation taxes.

```ts
const taxesController = new TaxesController(client);
```

## Class Name

`TaxesController`


# Get Taxes

Retrieve aviation tax data

```ts
async getTaxes(
  limit?: number,
  offset?: number,
  iataCode?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TaxResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `limit` | `number \| undefined` | Query, Optional | Number of results to return<br><br>**Default**: `100` |
| `offset` | `number \| undefined` | Query, Optional | Number of results to skip<br><br>**Default**: `0` |
| `iataCode` | `string \| undefined` | Query, Optional | IATA code |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TaxResponse`](../../doc/models/tax-response.md).

## Example Usage

```ts
const limit = 100;

const offset = 0;

try {
  const { result, ...httpResponse } = await taxesController.getTaxes(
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

