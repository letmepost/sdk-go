# PostTarget

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountId** | Pointer to **string** | letmepost platform_account id. When omitted, &#x60;platform&#x60; must be set and the org must have exactly one connected account for that platform. | [optional] 
**Platform** | Pointer to [**Platform**](Platform.md) | Auto-resolve hint. Used alone when the org has exactly one connected account for the platform; combined with &#x60;accountId&#x60; it must agree (else &#x60;targets.account.platform_mismatch&#x60;). | [optional] 
**Text** | Pointer to **string** | Per-target text override. Falls back to the top-level &#x60;text&#x60;. | [optional] 
**Media** | Pointer to [**[]MediaInput**](MediaInput.md) | Per-target media override. Falls back to the top-level &#x60;media&#x60;. | [optional] 
**FirstComment** | Pointer to [**FirstComment**](FirstComment.md) | Per-target first-comment override. | [optional] 
**Options** | Pointer to [**TargetOptions**](TargetOptions.md) |  | [optional] 

## Methods

### NewPostTarget

`func NewPostTarget() *PostTarget`

NewPostTarget instantiates a new PostTarget object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPostTargetWithDefaults

`func NewPostTargetWithDefaults() *PostTarget`

NewPostTargetWithDefaults instantiates a new PostTarget object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountId

`func (o *PostTarget) GetAccountId() string`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *PostTarget) GetAccountIdOk() (*string, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *PostTarget) SetAccountId(v string)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *PostTarget) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### GetPlatform

`func (o *PostTarget) GetPlatform() Platform`

GetPlatform returns the Platform field if non-nil, zero value otherwise.

### GetPlatformOk

`func (o *PostTarget) GetPlatformOk() (*Platform, bool)`

GetPlatformOk returns a tuple with the Platform field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatform

`func (o *PostTarget) SetPlatform(v Platform)`

SetPlatform sets Platform field to given value.

### HasPlatform

`func (o *PostTarget) HasPlatform() bool`

HasPlatform returns a boolean if a field has been set.

### GetText

`func (o *PostTarget) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *PostTarget) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *PostTarget) SetText(v string)`

SetText sets Text field to given value.

### HasText

`func (o *PostTarget) HasText() bool`

HasText returns a boolean if a field has been set.

### GetMedia

`func (o *PostTarget) GetMedia() []MediaInput`

GetMedia returns the Media field if non-nil, zero value otherwise.

### GetMediaOk

`func (o *PostTarget) GetMediaOk() (*[]MediaInput, bool)`

GetMediaOk returns a tuple with the Media field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMedia

`func (o *PostTarget) SetMedia(v []MediaInput)`

SetMedia sets Media field to given value.

### HasMedia

`func (o *PostTarget) HasMedia() bool`

HasMedia returns a boolean if a field has been set.

### GetFirstComment

`func (o *PostTarget) GetFirstComment() FirstComment`

GetFirstComment returns the FirstComment field if non-nil, zero value otherwise.

### GetFirstCommentOk

`func (o *PostTarget) GetFirstCommentOk() (*FirstComment, bool)`

GetFirstCommentOk returns a tuple with the FirstComment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstComment

`func (o *PostTarget) SetFirstComment(v FirstComment)`

SetFirstComment sets FirstComment field to given value.

### HasFirstComment

`func (o *PostTarget) HasFirstComment() bool`

HasFirstComment returns a boolean if a field has been set.

### GetOptions

`func (o *PostTarget) GetOptions() TargetOptions`

GetOptions returns the Options field if non-nil, zero value otherwise.

### GetOptionsOk

`func (o *PostTarget) GetOptionsOk() (*TargetOptions, bool)`

GetOptionsOk returns a tuple with the Options field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOptions

`func (o *PostTarget) SetOptions(v TargetOptions)`

SetOptions sets Options field to given value.

### HasOptions

`func (o *PostTarget) HasOptions() bool`

HasOptions returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


