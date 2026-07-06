# CreatePostRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Targets** | [**[]PostTarget**](PostTarget.md) |  | 
**Text** | Pointer to **string** | Default text applied to any target that omits its own &#x60;text&#x60;. | [optional] 
**Media** | Pointer to [**[]MediaInput**](MediaInput.md) | Default media applied to any target that omits its own &#x60;media&#x60;. | [optional] 
**FirstComment** | Pointer to [**FirstComment**](FirstComment.md) |  | [optional] 
**PublishNow** | Pointer to **bool** | Explicit immediate-publish mode. Mutually exclusive with &#x60;scheduledAt&#x60; (&#x60;mode_conflict&#x60;). When neither is set the request publishes immediately. | [optional] 
**ScheduledAt** | Pointer to **time.Time** | ISO-8601 timestamp at least 1 second in the future. When set, every target row is queued and the response is 202. Scheduled posts accept text and media (media refs persist and the worker reads them back at fire time); &#x60;firstComment&#x60; (rule &#x60;scheduledAt.no_first_comment&#x60;) and Bluesky reply threading (rule &#x60;scheduledAt.no_bluesky_reply&#x60;) require an immediate publish. | [optional] 
**ProfileId** | Pointer to **string** | Profile scope for this batch. Use to target a specific workspace when the API key or OAuth token is org-wide. Forbidden when the key is already scoped to a different profile (rule &#x60;profile.scope_mismatch&#x60;). Omit to fall back to the key&#39;s bound profile. | [optional] 

## Methods

### NewCreatePostRequest

`func NewCreatePostRequest(targets []PostTarget, ) *CreatePostRequest`

NewCreatePostRequest instantiates a new CreatePostRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreatePostRequestWithDefaults

`func NewCreatePostRequestWithDefaults() *CreatePostRequest`

NewCreatePostRequestWithDefaults instantiates a new CreatePostRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTargets

`func (o *CreatePostRequest) GetTargets() []PostTarget`

GetTargets returns the Targets field if non-nil, zero value otherwise.

### GetTargetsOk

`func (o *CreatePostRequest) GetTargetsOk() (*[]PostTarget, bool)`

GetTargetsOk returns a tuple with the Targets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargets

`func (o *CreatePostRequest) SetTargets(v []PostTarget)`

SetTargets sets Targets field to given value.


### GetText

`func (o *CreatePostRequest) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *CreatePostRequest) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *CreatePostRequest) SetText(v string)`

SetText sets Text field to given value.

### HasText

`func (o *CreatePostRequest) HasText() bool`

HasText returns a boolean if a field has been set.

### GetMedia

`func (o *CreatePostRequest) GetMedia() []MediaInput`

GetMedia returns the Media field if non-nil, zero value otherwise.

### GetMediaOk

`func (o *CreatePostRequest) GetMediaOk() (*[]MediaInput, bool)`

GetMediaOk returns a tuple with the Media field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMedia

`func (o *CreatePostRequest) SetMedia(v []MediaInput)`

SetMedia sets Media field to given value.

### HasMedia

`func (o *CreatePostRequest) HasMedia() bool`

HasMedia returns a boolean if a field has been set.

### GetFirstComment

`func (o *CreatePostRequest) GetFirstComment() FirstComment`

GetFirstComment returns the FirstComment field if non-nil, zero value otherwise.

### GetFirstCommentOk

`func (o *CreatePostRequest) GetFirstCommentOk() (*FirstComment, bool)`

GetFirstCommentOk returns a tuple with the FirstComment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstComment

`func (o *CreatePostRequest) SetFirstComment(v FirstComment)`

SetFirstComment sets FirstComment field to given value.

### HasFirstComment

`func (o *CreatePostRequest) HasFirstComment() bool`

HasFirstComment returns a boolean if a field has been set.

### GetPublishNow

`func (o *CreatePostRequest) GetPublishNow() bool`

GetPublishNow returns the PublishNow field if non-nil, zero value otherwise.

### GetPublishNowOk

`func (o *CreatePostRequest) GetPublishNowOk() (*bool, bool)`

GetPublishNowOk returns a tuple with the PublishNow field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublishNow

`func (o *CreatePostRequest) SetPublishNow(v bool)`

SetPublishNow sets PublishNow field to given value.

### HasPublishNow

`func (o *CreatePostRequest) HasPublishNow() bool`

HasPublishNow returns a boolean if a field has been set.

### GetScheduledAt

`func (o *CreatePostRequest) GetScheduledAt() time.Time`

GetScheduledAt returns the ScheduledAt field if non-nil, zero value otherwise.

### GetScheduledAtOk

`func (o *CreatePostRequest) GetScheduledAtOk() (*time.Time, bool)`

GetScheduledAtOk returns a tuple with the ScheduledAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScheduledAt

`func (o *CreatePostRequest) SetScheduledAt(v time.Time)`

SetScheduledAt sets ScheduledAt field to given value.

### HasScheduledAt

`func (o *CreatePostRequest) HasScheduledAt() bool`

HasScheduledAt returns a boolean if a field has been set.

### GetProfileId

`func (o *CreatePostRequest) GetProfileId() string`

GetProfileId returns the ProfileId field if non-nil, zero value otherwise.

### GetProfileIdOk

`func (o *CreatePostRequest) GetProfileIdOk() (*string, bool)`

GetProfileIdOk returns a tuple with the ProfileId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfileId

`func (o *CreatePostRequest) SetProfileId(v string)`

SetProfileId sets ProfileId field to given value.

### HasProfileId

`func (o *CreatePostRequest) HasProfileId() bool`

HasProfileId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


