# \MediaAPI

All URIs are relative to *https://api.letmepost.dev*

Method | HTTP request | Description
------------- | ------------- | -------------
[**V1MediaGet**](MediaAPI.md#V1MediaGet) | **Get** /v1/media | List uploaded media
[**V1MediaPost**](MediaAPI.md#V1MediaPost) | **Post** /v1/media | Upload media (multipart)



## V1MediaGet

> MediaListResponse V1MediaGet(ctx).ProfileId(profileId).Limit(limit).Cursor(cursor).Execute()

List uploaded media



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
	profileId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string |  (optional)
	limit := int32(56) // int32 |  (optional)
	cursor := "cursor_example" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MediaAPI.V1MediaGet(context.Background()).ProfileId(profileId).Limit(limit).Cursor(cursor).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MediaAPI.V1MediaGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V1MediaGet`: MediaListResponse
	fmt.Fprintf(os.Stdout, "Response from `MediaAPI.V1MediaGet`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiV1MediaGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **profileId** | **string** |  | 
 **limit** | **int32** |  | 
 **cursor** | **string** |  | 

### Return type

[**MediaListResponse**](MediaListResponse.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V1MediaPost

> CreateMediaResponse V1MediaPost(ctx).File(file).ProfileId(profileId).Execute()

Upload media (multipart)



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
	file := os.NewFile(1234, "some_file") // *os.File | The single file part. Multiple parts or any name other than `file` are rejected.
	profileId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Place the upload under this profile. Org-wide keys only — profile-scoped keys must omit this and inherit their own profile. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MediaAPI.V1MediaPost(context.Background()).File(file).ProfileId(profileId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MediaAPI.V1MediaPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `V1MediaPost`: CreateMediaResponse
	fmt.Fprintf(os.Stdout, "Response from `MediaAPI.V1MediaPost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiV1MediaPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **file** | ***os.File** | The single file part. Multiple parts or any name other than &#x60;file&#x60; are rejected. | 
 **profileId** | **string** | Place the upload under this profile. Org-wide keys only — profile-scoped keys must omit this and inherit their own profile. | 

### Return type

[**CreateMediaResponse**](CreateMediaResponse.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: multipart/form-data
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

