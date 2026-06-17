# \PostsAPI

All URIs are relative to *https://api.letmepost.dev*

Method | HTTP request | Description
------------- | ------------- | -------------
[**V1PostsGet**](PostsAPI.md#V1PostsGet) | **Get** /v1/posts | List posts (post log)
[**V1PostsIdDelete**](PostsAPI.md#V1PostsIdDelete) | **Delete** /v1/posts/{id} | Cancel a queued scheduled post
[**V1PostsIdGet**](PostsAPI.md#V1PostsIdGet) | **Get** /v1/posts/{id} | Fetch a single post with its publish attempts
[**V1PostsIdPatch**](PostsAPI.md#V1PostsIdPatch) | **Patch** /v1/posts/{id} | Reschedule a queued post
[**V1PostsPost**](PostsAPI.md#V1PostsPost) | **Post** /v1/posts | Publish or schedule a multi-target post



## V1PostsGet

> PostListResponse V1PostsGet(ctx).ProfileId(profileId).Platform(platform).Status(status).ErrorCode(errorCode).Q(q).After(after).Before(before).Limit(limit).Cursor(cursor).Execute()

List posts (post log)



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
	profileId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string |  (optional)
	platform := []openapiclient.Platform{openapiclient.Platform("bluesky")} // []Platform |  (optional)
	status := []openapiclient.PostStatus{openapiclient.PostStatus("queued")} // []PostStatus |  (optional)
	errorCode := []string{"Inner_example"} // []string |  (optional)
	q := "q_example" // string | Case-insensitive substring match on the post body. Wildcard characters are matched literally. (optional)
	after := time.Now() // time.Time | ISO-8601 lower bound on `createdAt` (exclusive). (optional)
	before := time.Now() // time.Time | ISO-8601 upper bound on `createdAt` (exclusive). (optional)
	limit := int32(56) // int32 |  (optional) (default to 50)
	cursor := "cursor_example" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PostsAPI.V1PostsGet(context.Background()).ProfileId(profileId).Platform(platform).Status(status).ErrorCode(errorCode).Q(q).After(after).Before(before).Limit(limit).Cursor(cursor).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PostsAPI.V1PostsGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V1PostsGet`: PostListResponse
	fmt.Fprintf(os.Stdout, "Response from `PostsAPI.V1PostsGet`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiV1PostsGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **profileId** | **string** |  | 
 **platform** | [**[]Platform**](Platform.md) |  | 
 **status** | [**[]PostStatus**](PostStatus.md) |  | 
 **errorCode** | **[]string** |  | 
 **q** | **string** | Case-insensitive substring match on the post body. Wildcard characters are matched literally. | 
 **after** | **time.Time** | ISO-8601 lower bound on &#x60;createdAt&#x60; (exclusive). | 
 **before** | **time.Time** | ISO-8601 upper bound on &#x60;createdAt&#x60; (exclusive). | 
 **limit** | **int32** |  | [default to 50]
 **cursor** | **string** |  | 

### Return type

[**PostListResponse**](PostListResponse.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V1PostsIdDelete

> V1PostsIdDelete200Response V1PostsIdDelete(ctx, id).Execute()

Cancel a queued scheduled post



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
	id := "id_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PostsAPI.V1PostsIdDelete(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PostsAPI.V1PostsIdDelete``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V1PostsIdDelete`: V1PostsIdDelete200Response
	fmt.Fprintf(os.Stdout, "Response from `PostsAPI.V1PostsIdDelete`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV1PostsIdDeleteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**V1PostsIdDelete200Response**](V1PostsIdDelete200Response.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V1PostsIdGet

> PostDetail V1PostsIdGet(ctx, id).Execute()

Fetch a single post with its publish attempts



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
	id := "id_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PostsAPI.V1PostsIdGet(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PostsAPI.V1PostsIdGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V1PostsIdGet`: PostDetail
	fmt.Fprintf(os.Stdout, "Response from `PostsAPI.V1PostsIdGet`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV1PostsIdGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**PostDetail**](PostDetail.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V1PostsIdPatch

> Post V1PostsIdPatch(ctx, id).V1PostsIdPatchRequest(v1PostsIdPatchRequest).Execute()

Reschedule a queued post



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
	id := "id_example" // string | 
	v1PostsIdPatchRequest := *openapiclient.NewV1PostsIdPatchRequest(time.Now()) // V1PostsIdPatchRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PostsAPI.V1PostsIdPatch(context.Background(), id).V1PostsIdPatchRequest(v1PostsIdPatchRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PostsAPI.V1PostsIdPatch``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V1PostsIdPatch`: Post
	fmt.Fprintf(os.Stdout, "Response from `PostsAPI.V1PostsIdPatch`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV1PostsIdPatchRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **v1PostsIdPatchRequest** | [**V1PostsIdPatchRequest**](V1PostsIdPatchRequest.md) |  | 

### Return type

[**Post**](Post.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V1PostsPost

> CreatePostResponse V1PostsPost(ctx).CreatePostRequest(createPostRequest).IdempotencyKey(idempotencyKey).Execute()

Publish or schedule a multi-target post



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
	createPostRequest := *openapiclient.NewCreatePostRequest([]openapiclient.PostTarget{*openapiclient.NewPostTarget()}) // CreatePostRequest | 
	idempotencyKey := "post-launch-2026-05-15-001" // string | Recommended on every write. Replays within 24 hours return the original response; conflicting bodies surface as `409 idempotency_conflict`. See [Idempotency](https://letmepost.dev/docs/idempotency/). (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PostsAPI.V1PostsPost(context.Background()).CreatePostRequest(createPostRequest).IdempotencyKey(idempotencyKey).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PostsAPI.V1PostsPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V1PostsPost`: CreatePostResponse
	fmt.Fprintf(os.Stdout, "Response from `PostsAPI.V1PostsPost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiV1PostsPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPostRequest** | [**CreatePostRequest**](CreatePostRequest.md) |  | 
 **idempotencyKey** | **string** | Recommended on every write. Replays within 24 hours return the original response; conflicting bodies surface as &#x60;409 idempotency_conflict&#x60;. See [Idempotency](https://letmepost.dev/docs/idempotency/). | 

### Return type

[**CreatePostResponse**](CreatePostResponse.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

