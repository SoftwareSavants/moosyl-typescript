# OutboundPaymentApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getBalance**](OutboundPaymentApi.md#getbalance) | **GET** /balance | Get balance |
| [**getOutboundPayment**](OutboundPaymentApi.md#getoutboundpayment) | **GET** /outbound-payment | List outbound payments |
| [**getOutboundPaymentById**](OutboundPaymentApi.md#getoutboundpaymentbyid) | **GET** /outbound-payment/{id} | Get outbound payment |
| [**postOutboundPayment**](OutboundPaymentApi.md#postoutboundpaymentoperation) | **POST** /outbound-payment | Create outbound payment |
| [**postOutboundPaymentByIdCancel**](OutboundPaymentApi.md#postoutboundpaymentbyidcancel) | **POST** /outbound-payment/{id}/cancel | Cancel outbound payment |



## getBalance

> GetBalance200Response getBalance()

Get balance

Your environment\&#39;s balance and what outbound payments can spend. Requires secret API key.

### Example

```ts
import {
  Configuration,
  OutboundPaymentApi,
} from '@moosyl/sdk';
import type { GetBalanceRequest } from '@moosyl/sdk';

async function example() {
  console.log("🚀 Testing @moosyl/sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: ApiKey
    apiKey: "YOUR API KEY",
  });
  const api = new OutboundPaymentApi(config);

  try {
    const data = await api.getBalance();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**GetBalance200Response**](GetBalance200Response.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Response for status 200 |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getOutboundPayment

> GetOutboundPayment200Response getOutboundPayment(page, pageSize, status)

List outbound payments

Newest first. Requires secret API key.

### Example

```ts
import {
  Configuration,
  OutboundPaymentApi,
} from '@moosyl/sdk';
import type { GetOutboundPaymentRequest } from '@moosyl/sdk';

async function example() {
  console.log("🚀 Testing @moosyl/sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: ApiKey
    apiKey: "YOUR API KEY",
  });
  const api = new OutboundPaymentApi(config);

  const body = {
    // GetProductsPageParameter (optional)
    page: ...,
    // GetProductsPageParameter (optional)
    pageSize: ...,
    // 'pending' | 'processing' | 'sent' | 'failed' | 'cancelled' (optional)
    status: status_example,
  } satisfies GetOutboundPaymentRequest;

  try {
    const data = await api.getOutboundPayment(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **page** | [](.md) |  | [Optional] [Defaults to `undefined`] |
| **pageSize** | [](.md) |  | [Optional] [Defaults to `undefined`] |
| **status** | `pending`, `processing`, `sent`, `failed`, `cancelled` |  | [Optional] [Defaults to `undefined`] [Enum: pending, processing, sent, failed, cancelled] |

### Return type

[**GetOutboundPayment200Response**](GetOutboundPayment200Response.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Response for status 200 |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getOutboundPaymentById

> PostOutboundPayment200Response getOutboundPaymentById(id)

Get outbound payment

Requires secret API key.

### Example

```ts
import {
  Configuration,
  OutboundPaymentApi,
} from '@moosyl/sdk';
import type { GetOutboundPaymentByIdRequest } from '@moosyl/sdk';

async function example() {
  console.log("🚀 Testing @moosyl/sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: ApiKey
    apiKey: "YOUR API KEY",
  });
  const api = new OutboundPaymentApi(config);

  const body = {
    // string
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies GetOutboundPaymentByIdRequest;

  try {
    const data = await api.getOutboundPaymentById(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` |  | [Defaults to `undefined`] |

### Return type

[**PostOutboundPayment200Response**](PostOutboundPayment200Response.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Response for status 200 |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## postOutboundPayment

> PostOutboundPayment200Response postOutboundPayment(idempotencyKey, postOutboundPaymentRequest)

Create outbound payment

Sends money from your balance to a wallet or a bank account. The amount plus the fee is set aside immediately (deposits first, then collected money); the transfer is then sent by Moosyl. Requires secret API key and an Idempotency-Key header.

### Example

```ts
import {
  Configuration,
  OutboundPaymentApi,
} from '@moosyl/sdk';
import type { PostOutboundPaymentOperationRequest } from '@moosyl/sdk';

async function example() {
  console.log("🚀 Testing @moosyl/sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: ApiKey
    apiKey: "YOUR API KEY",
  });
  const api = new OutboundPaymentApi(config);

  const body = {
    // string
    idempotencyKey: idempotencyKey_example,
    // PostOutboundPaymentRequest
    postOutboundPaymentRequest: ...,
  } satisfies PostOutboundPaymentOperationRequest;

  try {
    const data = await api.postOutboundPayment(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **idempotencyKey** | `string` |  | [Defaults to `undefined`] |
| **postOutboundPaymentRequest** | [PostOutboundPaymentRequest](PostOutboundPaymentRequest.md) |  | |

### Return type

[**PostOutboundPayment200Response**](PostOutboundPayment200Response.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: `application/json`, `application/x-www-form-urlencoded`, `multipart/form-data`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Response for status 200 |  -  |
| **201** | Response for status 201 |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## postOutboundPaymentByIdCancel

> PostOutboundPayment200Response postOutboundPaymentByIdCancel(id)

Cancel outbound payment

Cancels a transfer that\&#39;s still pending; its amount and fee go back to your balance. Requires secret API key.

### Example

```ts
import {
  Configuration,
  OutboundPaymentApi,
} from '@moosyl/sdk';
import type { PostOutboundPaymentByIdCancelRequest } from '@moosyl/sdk';

async function example() {
  console.log("🚀 Testing @moosyl/sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: ApiKey
    apiKey: "YOUR API KEY",
  });
  const api = new OutboundPaymentApi(config);

  const body = {
    // string
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies PostOutboundPaymentByIdCancelRequest;

  try {
    const data = await api.postOutboundPaymentByIdCancel(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` |  | [Defaults to `undefined`] |

### Return type

[**PostOutboundPayment200Response**](PostOutboundPayment200Response.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Response for status 200 |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

