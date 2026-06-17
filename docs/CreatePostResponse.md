# CreatePostResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Batch id — unique per request, ties the per-target rows together for audit. | 
**Status** | **string** | &#x60;queued&#x60;: all targets queued for a scheduled publish (202). &#x60;published&#x60;: every target succeeded. &#x60;partial_failed&#x60;: mixed outcomes. &#x60;failed&#x60;: every target failed. | 
**CreatedAt** | **time.Time** |  | 
**ScheduledAt** | Pointer to **time.Time** | Set when the batch was scheduled (202 responses). | [optional] 
**Results** | [**[]PostTargetResult**](PostTargetResult.md) |  | 

## Methods

### NewCreatePostResponse

`func NewCreatePostResponse(id string, status string, createdAt time.Time, results []PostTargetResult, ) *CreatePostResponse`

NewCreatePostResponse instantiates a new CreatePostResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreatePostResponseWithDefaults

`func NewCreatePostResponseWithDefaults() *CreatePostResponse`

NewCreatePostResponseWithDefaults instantiates a new CreatePostResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *CreatePostResponse) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CreatePostResponse) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CreatePostResponse) SetId(v string)`

SetId sets Id field to given value.


### GetStatus

`func (o *CreatePostResponse) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *CreatePostResponse) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *CreatePostResponse) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetCreatedAt

`func (o *CreatePostResponse) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *CreatePostResponse) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *CreatePostResponse) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetScheduledAt

`func (o *CreatePostResponse) GetScheduledAt() time.Time`

GetScheduledAt returns the ScheduledAt field if non-nil, zero value otherwise.

### GetScheduledAtOk

`func (o *CreatePostResponse) GetScheduledAtOk() (*time.Time, bool)`

GetScheduledAtOk returns a tuple with the ScheduledAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScheduledAt

`func (o *CreatePostResponse) SetScheduledAt(v time.Time)`

SetScheduledAt sets ScheduledAt field to given value.

### HasScheduledAt

`func (o *CreatePostResponse) HasScheduledAt() bool`

HasScheduledAt returns a boolean if a field has been set.

### GetResults

`func (o *CreatePostResponse) GetResults() []PostTargetResult`

GetResults returns the Results field if non-nil, zero value otherwise.

### GetResultsOk

`func (o *CreatePostResponse) GetResultsOk() (*[]PostTargetResult, bool)`

GetResultsOk returns a tuple with the Results field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResults

`func (o *CreatePostResponse) SetResults(v []PostTargetResult)`

SetResults sets Results field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


