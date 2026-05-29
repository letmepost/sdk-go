# PostTargetResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountId** | **string** | Echo of the resolved account id for this target. | 
**Platform** | [**Platform**](Platform.md) |  | 
**PostId** | Pointer to **string** | letmepost-side post row id for this target. Use with &#x60;GET /v1/posts/{id}&#x60;. | [optional] 
**Status** | [**PostStatus**](PostStatus.md) |  | 
**Uri** | Pointer to **string** | Platform-native URI (e.g. AT Proto &#x60;at://…&#x60; for Bluesky, post URN for LinkedIn). | [optional] 
**Cid** | Pointer to **string** | Content id (Bluesky only). | [optional] 
**FirstCommentUri** | Pointer to **string** |  | [optional] 
**FirstCommentCid** | Pointer to **string** |  | [optional] 
**Warnings** | Pointer to [**[]PostTargetResultWarningsInner**](PostTargetResultWarningsInner.md) |  | [optional] 
**Error** | Pointer to [**PostTargetResultError**](PostTargetResultError.md) |  | [optional] 

## Methods

### NewPostTargetResult

`func NewPostTargetResult(accountId string, platform Platform, status PostStatus, ) *PostTargetResult`

NewPostTargetResult instantiates a new PostTargetResult object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPostTargetResultWithDefaults

`func NewPostTargetResultWithDefaults() *PostTargetResult`

NewPostTargetResultWithDefaults instantiates a new PostTargetResult object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountId

`func (o *PostTargetResult) GetAccountId() string`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *PostTargetResult) GetAccountIdOk() (*string, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *PostTargetResult) SetAccountId(v string)`

SetAccountId sets AccountId field to given value.


### GetPlatform

`func (o *PostTargetResult) GetPlatform() Platform`

GetPlatform returns the Platform field if non-nil, zero value otherwise.

### GetPlatformOk

`func (o *PostTargetResult) GetPlatformOk() (*Platform, bool)`

GetPlatformOk returns a tuple with the Platform field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatform

`func (o *PostTargetResult) SetPlatform(v Platform)`

SetPlatform sets Platform field to given value.


### GetPostId

`func (o *PostTargetResult) GetPostId() string`

GetPostId returns the PostId field if non-nil, zero value otherwise.

### GetPostIdOk

`func (o *PostTargetResult) GetPostIdOk() (*string, bool)`

GetPostIdOk returns a tuple with the PostId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPostId

`func (o *PostTargetResult) SetPostId(v string)`

SetPostId sets PostId field to given value.

### HasPostId

`func (o *PostTargetResult) HasPostId() bool`

HasPostId returns a boolean if a field has been set.

### GetStatus

`func (o *PostTargetResult) GetStatus() PostStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *PostTargetResult) GetStatusOk() (*PostStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *PostTargetResult) SetStatus(v PostStatus)`

SetStatus sets Status field to given value.


### GetUri

`func (o *PostTargetResult) GetUri() string`

GetUri returns the Uri field if non-nil, zero value otherwise.

### GetUriOk

`func (o *PostTargetResult) GetUriOk() (*string, bool)`

GetUriOk returns a tuple with the Uri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUri

`func (o *PostTargetResult) SetUri(v string)`

SetUri sets Uri field to given value.

### HasUri

`func (o *PostTargetResult) HasUri() bool`

HasUri returns a boolean if a field has been set.

### GetCid

`func (o *PostTargetResult) GetCid() string`

GetCid returns the Cid field if non-nil, zero value otherwise.

### GetCidOk

`func (o *PostTargetResult) GetCidOk() (*string, bool)`

GetCidOk returns a tuple with the Cid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCid

`func (o *PostTargetResult) SetCid(v string)`

SetCid sets Cid field to given value.

### HasCid

`func (o *PostTargetResult) HasCid() bool`

HasCid returns a boolean if a field has been set.

### GetFirstCommentUri

`func (o *PostTargetResult) GetFirstCommentUri() string`

GetFirstCommentUri returns the FirstCommentUri field if non-nil, zero value otherwise.

### GetFirstCommentUriOk

`func (o *PostTargetResult) GetFirstCommentUriOk() (*string, bool)`

GetFirstCommentUriOk returns a tuple with the FirstCommentUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstCommentUri

`func (o *PostTargetResult) SetFirstCommentUri(v string)`

SetFirstCommentUri sets FirstCommentUri field to given value.

### HasFirstCommentUri

`func (o *PostTargetResult) HasFirstCommentUri() bool`

HasFirstCommentUri returns a boolean if a field has been set.

### GetFirstCommentCid

`func (o *PostTargetResult) GetFirstCommentCid() string`

GetFirstCommentCid returns the FirstCommentCid field if non-nil, zero value otherwise.

### GetFirstCommentCidOk

`func (o *PostTargetResult) GetFirstCommentCidOk() (*string, bool)`

GetFirstCommentCidOk returns a tuple with the FirstCommentCid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstCommentCid

`func (o *PostTargetResult) SetFirstCommentCid(v string)`

SetFirstCommentCid sets FirstCommentCid field to given value.

### HasFirstCommentCid

`func (o *PostTargetResult) HasFirstCommentCid() bool`

HasFirstCommentCid returns a boolean if a field has been set.

### GetWarnings

`func (o *PostTargetResult) GetWarnings() []PostTargetResultWarningsInner`

GetWarnings returns the Warnings field if non-nil, zero value otherwise.

### GetWarningsOk

`func (o *PostTargetResult) GetWarningsOk() (*[]PostTargetResultWarningsInner, bool)`

GetWarningsOk returns a tuple with the Warnings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarnings

`func (o *PostTargetResult) SetWarnings(v []PostTargetResultWarningsInner)`

SetWarnings sets Warnings field to given value.

### HasWarnings

`func (o *PostTargetResult) HasWarnings() bool`

HasWarnings returns a boolean if a field has been set.

### GetError

`func (o *PostTargetResult) GetError() PostTargetResultError`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *PostTargetResult) GetErrorOk() (*PostTargetResultError, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *PostTargetResult) SetError(v PostTargetResultError)`

SetError sets Error field to given value.

### HasError

`func (o *PostTargetResult) HasError() bool`

HasError returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


