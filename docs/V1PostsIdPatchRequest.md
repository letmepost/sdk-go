# V1PostsIdPatchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ScheduledAt** | **time.Time** | ISO-8601 timestamp with timezone. Must be at least 1 second in the future. | 

## Methods

### NewV1PostsIdPatchRequest

`func NewV1PostsIdPatchRequest(scheduledAt time.Time, ) *V1PostsIdPatchRequest`

NewV1PostsIdPatchRequest instantiates a new V1PostsIdPatchRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewV1PostsIdPatchRequestWithDefaults

`func NewV1PostsIdPatchRequestWithDefaults() *V1PostsIdPatchRequest`

NewV1PostsIdPatchRequestWithDefaults instantiates a new V1PostsIdPatchRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetScheduledAt

`func (o *V1PostsIdPatchRequest) GetScheduledAt() time.Time`

GetScheduledAt returns the ScheduledAt field if non-nil, zero value otherwise.

### GetScheduledAtOk

`func (o *V1PostsIdPatchRequest) GetScheduledAtOk() (*time.Time, bool)`

GetScheduledAtOk returns a tuple with the ScheduledAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScheduledAt

`func (o *V1PostsIdPatchRequest) SetScheduledAt(v time.Time)`

SetScheduledAt sets ScheduledAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


