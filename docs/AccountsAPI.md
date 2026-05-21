# \AccountsAPI

All URIs are relative to *https://api.letmepost.dev*

Method | HTTP request | Description
------------- | ------------- | -------------
[**V1AccountsConnectPlatformCompletePost**](AccountsAPI.md#V1AccountsConnectPlatformCompletePost) | **Post** /v1/accounts/connect/{platform}/complete | Finish a connect flow
[**V1AccountsConnectPlatformPost**](AccountsAPI.md#V1AccountsConnectPlatformPost) | **Post** /v1/accounts/connect/{platform} | Start a connect flow
[**V1AccountsGet**](AccountsAPI.md#V1AccountsGet) | **Get** /v1/accounts | List connected accounts
[**V1AccountsIdDelete**](AccountsAPI.md#V1AccountsIdDelete) | **Delete** /v1/accounts/{id} | Disconnect (hard delete)
[**V1AccountsIdGet**](AccountsAPI.md#V1AccountsIdGet) | **Get** /v1/accounts/{id} | Fetch a connected account
[**V1AccountsIdPinterestBoardsGet**](AccountsAPI.md#V1AccountsIdPinterestBoardsGet) | **Get** /v1/accounts/{id}/pinterest/boards | List Pinterest boards on a connected account
[**V1AccountsIdPinterestBoardsPost**](AccountsAPI.md#V1AccountsIdPinterestBoardsPost) | **Post** /v1/accounts/{id}/pinterest/boards | Create a Pinterest board
[**V1AccountsIdPinterestDefaultBoardPatch**](AccountsAPI.md#V1AccountsIdPinterestDefaultBoardPatch) | **Patch** /v1/accounts/{id}/pinterest/default-board | Set the default Pinterest board for publishes



## V1AccountsConnectPlatformCompletePost

> Account V1AccountsConnectPlatformCompletePost(ctx, platform).V1AccountsConnectPlatformCompletePostRequest(v1AccountsConnectPlatformCompletePostRequest).Execute()

Finish a connect flow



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
	platform := openapiclient.Platform("bluesky") // Platform | 
	v1AccountsConnectPlatformCompletePostRequest := *openapiclient.NewV1AccountsConnectPlatformCompletePostRequest() // V1AccountsConnectPlatformCompletePostRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AccountsAPI.V1AccountsConnectPlatformCompletePost(context.Background(), platform).V1AccountsConnectPlatformCompletePostRequest(v1AccountsConnectPlatformCompletePostRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AccountsAPI.V1AccountsConnectPlatformCompletePost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V1AccountsConnectPlatformCompletePost`: Account
	fmt.Fprintf(os.Stdout, "Response from `AccountsAPI.V1AccountsConnectPlatformCompletePost`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**platform** | [**Platform**](.md) |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV1AccountsConnectPlatformCompletePostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **v1AccountsConnectPlatformCompletePostRequest** | [**V1AccountsConnectPlatformCompletePostRequest**](V1AccountsConnectPlatformCompletePostRequest.md) |  | 

### Return type

[**Account**](Account.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V1AccountsConnectPlatformPost

> ConnectDescriptorResponse V1AccountsConnectPlatformPost(ctx, platform).V1AccountsConnectPlatformPostRequest(v1AccountsConnectPlatformPostRequest).Execute()

Start a connect flow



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
	platform := openapiclient.Platform("bluesky") // Platform | 
	v1AccountsConnectPlatformPostRequest := *openapiclient.NewV1AccountsConnectPlatformPostRequest() // V1AccountsConnectPlatformPostRequest |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AccountsAPI.V1AccountsConnectPlatformPost(context.Background(), platform).V1AccountsConnectPlatformPostRequest(v1AccountsConnectPlatformPostRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AccountsAPI.V1AccountsConnectPlatformPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V1AccountsConnectPlatformPost`: ConnectDescriptorResponse
	fmt.Fprintf(os.Stdout, "Response from `AccountsAPI.V1AccountsConnectPlatformPost`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**platform** | [**Platform**](.md) |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV1AccountsConnectPlatformPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **v1AccountsConnectPlatformPostRequest** | [**V1AccountsConnectPlatformPostRequest**](V1AccountsConnectPlatformPostRequest.md) |  | 

### Return type

[**ConnectDescriptorResponse**](ConnectDescriptorResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V1AccountsGet

> AccountListResponse V1AccountsGet(ctx).ProfileId(profileId).Execute()

List connected accounts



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
	profileId := "profileId_example" // string | Narrow to a single profile. Malformed values match nothing rather than 400 (preserves the dashboard's profile-switcher contract). (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AccountsAPI.V1AccountsGet(context.Background()).ProfileId(profileId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AccountsAPI.V1AccountsGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V1AccountsGet`: AccountListResponse
	fmt.Fprintf(os.Stdout, "Response from `AccountsAPI.V1AccountsGet`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiV1AccountsGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **profileId** | **string** | Narrow to a single profile. Malformed values match nothing rather than 400 (preserves the dashboard&#39;s profile-switcher contract). | 

### Return type

[**AccountListResponse**](AccountListResponse.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V1AccountsIdDelete

> DeletedResponse V1AccountsIdDelete(ctx, id).Execute()

Disconnect (hard delete)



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
	resp, r, err := apiClient.AccountsAPI.V1AccountsIdDelete(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AccountsAPI.V1AccountsIdDelete``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V1AccountsIdDelete`: DeletedResponse
	fmt.Fprintf(os.Stdout, "Response from `AccountsAPI.V1AccountsIdDelete`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV1AccountsIdDeleteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**DeletedResponse**](DeletedResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V1AccountsIdGet

> Account V1AccountsIdGet(ctx, id).Execute()

Fetch a connected account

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
	resp, r, err := apiClient.AccountsAPI.V1AccountsIdGet(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AccountsAPI.V1AccountsIdGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V1AccountsIdGet`: Account
	fmt.Fprintf(os.Stdout, "Response from `AccountsAPI.V1AccountsIdGet`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV1AccountsIdGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**Account**](Account.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V1AccountsIdPinterestBoardsGet

> V1AccountsIdPinterestBoardsGet200Response V1AccountsIdPinterestBoardsGet(ctx, id).Execute()

List Pinterest boards on a connected account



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
	resp, r, err := apiClient.AccountsAPI.V1AccountsIdPinterestBoardsGet(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AccountsAPI.V1AccountsIdPinterestBoardsGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V1AccountsIdPinterestBoardsGet`: V1AccountsIdPinterestBoardsGet200Response
	fmt.Fprintf(os.Stdout, "Response from `AccountsAPI.V1AccountsIdPinterestBoardsGet`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV1AccountsIdPinterestBoardsGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**V1AccountsIdPinterestBoardsGet200Response**](V1AccountsIdPinterestBoardsGet200Response.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V1AccountsIdPinterestBoardsPost

> V1AccountsIdPinterestBoardsPost200Response V1AccountsIdPinterestBoardsPost(ctx, id).V1AccountsIdPinterestBoardsPostRequest(v1AccountsIdPinterestBoardsPostRequest).IdempotencyKey(idempotencyKey).Execute()

Create a Pinterest board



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
	v1AccountsIdPinterestBoardsPostRequest := *openapiclient.NewV1AccountsIdPinterestBoardsPostRequest("Name_example") // V1AccountsIdPinterestBoardsPostRequest | 
	idempotencyKey := "post-launch-2026-05-15-001" // string | Recommended on every write. Replays within 24 hours return the original response; conflicting bodies surface as `409 idempotency_conflict`. See [Idempotency](https://letmepost.dev/docs/idempotency/). (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AccountsAPI.V1AccountsIdPinterestBoardsPost(context.Background(), id).V1AccountsIdPinterestBoardsPostRequest(v1AccountsIdPinterestBoardsPostRequest).IdempotencyKey(idempotencyKey).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AccountsAPI.V1AccountsIdPinterestBoardsPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V1AccountsIdPinterestBoardsPost`: V1AccountsIdPinterestBoardsPost200Response
	fmt.Fprintf(os.Stdout, "Response from `AccountsAPI.V1AccountsIdPinterestBoardsPost`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV1AccountsIdPinterestBoardsPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **v1AccountsIdPinterestBoardsPostRequest** | [**V1AccountsIdPinterestBoardsPostRequest**](V1AccountsIdPinterestBoardsPostRequest.md) |  | 
 **idempotencyKey** | **string** | Recommended on every write. Replays within 24 hours return the original response; conflicting bodies surface as &#x60;409 idempotency_conflict&#x60;. See [Idempotency](https://letmepost.dev/docs/idempotency/). | 

### Return type

[**V1AccountsIdPinterestBoardsPost200Response**](V1AccountsIdPinterestBoardsPost200Response.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V1AccountsIdPinterestDefaultBoardPatch

> V1AccountsIdPinterestDefaultBoardPatch200Response V1AccountsIdPinterestDefaultBoardPatch(ctx, id).V1AccountsIdPinterestDefaultBoardPatchRequest(v1AccountsIdPinterestDefaultBoardPatchRequest).Execute()

Set the default Pinterest board for publishes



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
	v1AccountsIdPinterestDefaultBoardPatchRequest := *openapiclient.NewV1AccountsIdPinterestDefaultBoardPatchRequest("BoardId_example") // V1AccountsIdPinterestDefaultBoardPatchRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AccountsAPI.V1AccountsIdPinterestDefaultBoardPatch(context.Background(), id).V1AccountsIdPinterestDefaultBoardPatchRequest(v1AccountsIdPinterestDefaultBoardPatchRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AccountsAPI.V1AccountsIdPinterestDefaultBoardPatch``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V1AccountsIdPinterestDefaultBoardPatch`: V1AccountsIdPinterestDefaultBoardPatch200Response
	fmt.Fprintf(os.Stdout, "Response from `AccountsAPI.V1AccountsIdPinterestDefaultBoardPatch`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV1AccountsIdPinterestDefaultBoardPatchRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **v1AccountsIdPinterestDefaultBoardPatchRequest** | [**V1AccountsIdPinterestDefaultBoardPatchRequest**](V1AccountsIdPinterestDefaultBoardPatchRequest.md) |  | 

### Return type

[**V1AccountsIdPinterestDefaultBoardPatch200Response**](V1AccountsIdPinterestDefaultBoardPatch200Response.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

