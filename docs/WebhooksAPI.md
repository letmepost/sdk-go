# \WebhooksAPI

All URIs are relative to *https://api.letmepost.dev*

Method | HTTP request | Description
------------- | ------------- | -------------
[**V1WebhookEndpointsGet**](WebhooksAPI.md#V1WebhookEndpointsGet) | **Get** /v1/webhook-endpoints | List webhook endpoints
[**V1WebhookEndpointsIdDelete**](WebhooksAPI.md#V1WebhookEndpointsIdDelete) | **Delete** /v1/webhook-endpoints/{id} | Delete a webhook endpoint
[**V1WebhookEndpointsIdGet**](WebhooksAPI.md#V1WebhookEndpointsIdGet) | **Get** /v1/webhook-endpoints/{id} | Fetch a webhook endpoint
[**V1WebhookEndpointsIdPatch**](WebhooksAPI.md#V1WebhookEndpointsIdPatch) | **Patch** /v1/webhook-endpoints/{id} | Update a webhook endpoint
[**V1WebhookEndpointsIdTestPost**](WebhooksAPI.md#V1WebhookEndpointsIdTestPost) | **Post** /v1/webhook-endpoints/{id}/test | Send a synthetic test delivery
[**V1WebhookEndpointsPost**](WebhooksAPI.md#V1WebhookEndpointsPost) | **Post** /v1/webhook-endpoints | Register a webhook endpoint



## V1WebhookEndpointsGet

> WebhookEndpointListResponse V1WebhookEndpointsGet(ctx).Execute()

List webhook endpoints

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WebhooksAPI.V1WebhookEndpointsGet(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WebhooksAPI.V1WebhookEndpointsGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V1WebhookEndpointsGet`: WebhookEndpointListResponse
	fmt.Fprintf(os.Stdout, "Response from `WebhooksAPI.V1WebhookEndpointsGet`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiV1WebhookEndpointsGetRequest struct via the builder pattern


### Return type

[**WebhookEndpointListResponse**](WebhookEndpointListResponse.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V1WebhookEndpointsIdDelete

> DeletedResponse V1WebhookEndpointsIdDelete(ctx, id).Execute()

Delete a webhook endpoint



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
	id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WebhooksAPI.V1WebhookEndpointsIdDelete(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WebhooksAPI.V1WebhookEndpointsIdDelete``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V1WebhookEndpointsIdDelete`: DeletedResponse
	fmt.Fprintf(os.Stdout, "Response from `WebhooksAPI.V1WebhookEndpointsIdDelete`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV1WebhookEndpointsIdDeleteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**DeletedResponse**](DeletedResponse.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V1WebhookEndpointsIdGet

> WebhookEndpoint V1WebhookEndpointsIdGet(ctx, id).Execute()

Fetch a webhook endpoint

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
	id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WebhooksAPI.V1WebhookEndpointsIdGet(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WebhooksAPI.V1WebhookEndpointsIdGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V1WebhookEndpointsIdGet`: WebhookEndpoint
	fmt.Fprintf(os.Stdout, "Response from `WebhooksAPI.V1WebhookEndpointsIdGet`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV1WebhookEndpointsIdGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**WebhookEndpoint**](WebhookEndpoint.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V1WebhookEndpointsIdPatch

> WebhookEndpoint V1WebhookEndpointsIdPatch(ctx, id).UpdateWebhookEndpointRequest(updateWebhookEndpointRequest).Execute()

Update a webhook endpoint



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
	id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
	updateWebhookEndpointRequest := *openapiclient.NewUpdateWebhookEndpointRequest() // UpdateWebhookEndpointRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WebhooksAPI.V1WebhookEndpointsIdPatch(context.Background(), id).UpdateWebhookEndpointRequest(updateWebhookEndpointRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WebhooksAPI.V1WebhookEndpointsIdPatch``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V1WebhookEndpointsIdPatch`: WebhookEndpoint
	fmt.Fprintf(os.Stdout, "Response from `WebhooksAPI.V1WebhookEndpointsIdPatch`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV1WebhookEndpointsIdPatchRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateWebhookEndpointRequest** | [**UpdateWebhookEndpointRequest**](UpdateWebhookEndpointRequest.md) |  | 

### Return type

[**WebhookEndpoint**](WebhookEndpoint.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V1WebhookEndpointsIdTestPost

> TestWebhookDeliveryResponse V1WebhookEndpointsIdTestPost(ctx, id).TestWebhookDeliveryRequest(testWebhookDeliveryRequest).Execute()

Send a synthetic test delivery



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
	id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
	testWebhookDeliveryRequest := *openapiclient.NewTestWebhookDeliveryRequest() // TestWebhookDeliveryRequest |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WebhooksAPI.V1WebhookEndpointsIdTestPost(context.Background(), id).TestWebhookDeliveryRequest(testWebhookDeliveryRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WebhooksAPI.V1WebhookEndpointsIdTestPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V1WebhookEndpointsIdTestPost`: TestWebhookDeliveryResponse
	fmt.Fprintf(os.Stdout, "Response from `WebhooksAPI.V1WebhookEndpointsIdTestPost`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV1WebhookEndpointsIdTestPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **testWebhookDeliveryRequest** | [**TestWebhookDeliveryRequest**](TestWebhookDeliveryRequest.md) |  | 

### Return type

[**TestWebhookDeliveryResponse**](TestWebhookDeliveryResponse.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V1WebhookEndpointsPost

> WebhookEndpointWithSecret V1WebhookEndpointsPost(ctx).CreateWebhookEndpointRequest(createWebhookEndpointRequest).IdempotencyKey(idempotencyKey).Execute()

Register a webhook endpoint



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
	createWebhookEndpointRequest := *openapiclient.NewCreateWebhookEndpointRequest("https://hooks.example.com/letmepost") // CreateWebhookEndpointRequest | 
	idempotencyKey := "post-launch-2026-05-15-001" // string | Recommended on every write. Replays within 24 hours return the original response; conflicting bodies surface as `409 idempotency_conflict`. See [Idempotency](https://letmepost.dev/docs/idempotency/). (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WebhooksAPI.V1WebhookEndpointsPost(context.Background()).CreateWebhookEndpointRequest(createWebhookEndpointRequest).IdempotencyKey(idempotencyKey).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WebhooksAPI.V1WebhookEndpointsPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V1WebhookEndpointsPost`: WebhookEndpointWithSecret
	fmt.Fprintf(os.Stdout, "Response from `WebhooksAPI.V1WebhookEndpointsPost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiV1WebhookEndpointsPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createWebhookEndpointRequest** | [**CreateWebhookEndpointRequest**](CreateWebhookEndpointRequest.md) |  | 
 **idempotencyKey** | **string** | Recommended on every write. Replays within 24 hours return the original response; conflicting bodies surface as &#x60;409 idempotency_conflict&#x60;. See [Idempotency](https://letmepost.dev/docs/idempotency/). | 

### Return type

[**WebhookEndpointWithSecret**](WebhookEndpointWithSecret.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

