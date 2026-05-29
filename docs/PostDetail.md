# PostDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**ProfileId** | **string** |  | 
**AccountId** | **string** |  | 
**Account** | [**PostAccount**](PostAccount.md) |  | 
**Platform** | [**Platform**](Platform.md) |  | 
**Status** | [**PostStatus**](PostStatus.md) |  | 
**Text** | **string** |  | 
**MediaRefs** | **[]interface{}** |  | 
**ScheduledAt** | **time.Time** |  | 
**PublishedAt** | **time.Time** |  | 
**PlatformUri** | **string** |  | 
**PlatformCid** | **string** |  | 
**Error** | Pointer to **interface{}** |  | [optional] 
**CreatedAt** | **time.Time** |  | 
**UpdatedAt** | **time.Time** |  | 
**Attempts** | [**[]PostAttempt**](PostAttempt.md) |  | 

## Methods

### NewPostDetail

`func NewPostDetail(id string, profileId string, accountId string, account PostAccount, platform Platform, status PostStatus, text string, mediaRefs []interface{}, scheduledAt time.Time, publishedAt time.Time, platformUri string, platformCid string, createdAt time.Time, updatedAt time.Time, attempts []PostAttempt, ) *PostDetail`

NewPostDetail instantiates a new PostDetail object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPostDetailWithDefaults

`func NewPostDetailWithDefaults() *PostDetail`

NewPostDetailWithDefaults instantiates a new PostDetail object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *PostDetail) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *PostDetail) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *PostDetail) SetId(v string)`

SetId sets Id field to given value.


### GetProfileId

`func (o *PostDetail) GetProfileId() string`

GetProfileId returns the ProfileId field if non-nil, zero value otherwise.

### GetProfileIdOk

`func (o *PostDetail) GetProfileIdOk() (*string, bool)`

GetProfileIdOk returns a tuple with the ProfileId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfileId

`func (o *PostDetail) SetProfileId(v string)`

SetProfileId sets ProfileId field to given value.


### GetAccountId

`func (o *PostDetail) GetAccountId() string`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *PostDetail) GetAccountIdOk() (*string, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *PostDetail) SetAccountId(v string)`

SetAccountId sets AccountId field to given value.


### GetAccount

`func (o *PostDetail) GetAccount() PostAccount`

GetAccount returns the Account field if non-nil, zero value otherwise.

### GetAccountOk

`func (o *PostDetail) GetAccountOk() (*PostAccount, bool)`

GetAccountOk returns a tuple with the Account field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccount

`func (o *PostDetail) SetAccount(v PostAccount)`

SetAccount sets Account field to given value.


### GetPlatform

`func (o *PostDetail) GetPlatform() Platform`

GetPlatform returns the Platform field if non-nil, zero value otherwise.

### GetPlatformOk

`func (o *PostDetail) GetPlatformOk() (*Platform, bool)`

GetPlatformOk returns a tuple with the Platform field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatform

`func (o *PostDetail) SetPlatform(v Platform)`

SetPlatform sets Platform field to given value.


### GetStatus

`func (o *PostDetail) GetStatus() PostStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *PostDetail) GetStatusOk() (*PostStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *PostDetail) SetStatus(v PostStatus)`

SetStatus sets Status field to given value.


### GetText

`func (o *PostDetail) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *PostDetail) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *PostDetail) SetText(v string)`

SetText sets Text field to given value.


### GetMediaRefs

`func (o *PostDetail) GetMediaRefs() []interface{}`

GetMediaRefs returns the MediaRefs field if non-nil, zero value otherwise.

### GetMediaRefsOk

`func (o *PostDetail) GetMediaRefsOk() (*[]interface{}, bool)`

GetMediaRefsOk returns a tuple with the MediaRefs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMediaRefs

`func (o *PostDetail) SetMediaRefs(v []interface{})`

SetMediaRefs sets MediaRefs field to given value.


### GetScheduledAt

`func (o *PostDetail) GetScheduledAt() time.Time`

GetScheduledAt returns the ScheduledAt field if non-nil, zero value otherwise.

### GetScheduledAtOk

`func (o *PostDetail) GetScheduledAtOk() (*time.Time, bool)`

GetScheduledAtOk returns a tuple with the ScheduledAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScheduledAt

`func (o *PostDetail) SetScheduledAt(v time.Time)`

SetScheduledAt sets ScheduledAt field to given value.


### GetPublishedAt

`func (o *PostDetail) GetPublishedAt() time.Time`

GetPublishedAt returns the PublishedAt field if non-nil, zero value otherwise.

### GetPublishedAtOk

`func (o *PostDetail) GetPublishedAtOk() (*time.Time, bool)`

GetPublishedAtOk returns a tuple with the PublishedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublishedAt

`func (o *PostDetail) SetPublishedAt(v time.Time)`

SetPublishedAt sets PublishedAt field to given value.


### GetPlatformUri

`func (o *PostDetail) GetPlatformUri() string`

GetPlatformUri returns the PlatformUri field if non-nil, zero value otherwise.

### GetPlatformUriOk

`func (o *PostDetail) GetPlatformUriOk() (*string, bool)`

GetPlatformUriOk returns a tuple with the PlatformUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatformUri

`func (o *PostDetail) SetPlatformUri(v string)`

SetPlatformUri sets PlatformUri field to given value.


### GetPlatformCid

`func (o *PostDetail) GetPlatformCid() string`

GetPlatformCid returns the PlatformCid field if non-nil, zero value otherwise.

### GetPlatformCidOk

`func (o *PostDetail) GetPlatformCidOk() (*string, bool)`

GetPlatformCidOk returns a tuple with the PlatformCid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatformCid

`func (o *PostDetail) SetPlatformCid(v string)`

SetPlatformCid sets PlatformCid field to given value.


### GetError

`func (o *PostDetail) GetError() interface{}`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *PostDetail) GetErrorOk() (*interface{}, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *PostDetail) SetError(v interface{})`

SetError sets Error field to given value.

### HasError

`func (o *PostDetail) HasError() bool`

HasError returns a boolean if a field has been set.

### SetErrorNil

`func (o *PostDetail) SetErrorNil(b bool)`

 SetErrorNil sets the value for Error to be an explicit nil

### UnsetError
`func (o *PostDetail) UnsetError()`

UnsetError ensures that no value is present for Error, not even an explicit nil
### GetCreatedAt

`func (o *PostDetail) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *PostDetail) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *PostDetail) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetUpdatedAt

`func (o *PostDetail) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *PostDetail) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *PostDetail) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.


### GetAttempts

`func (o *PostDetail) GetAttempts() []PostAttempt`

GetAttempts returns the Attempts field if non-nil, zero value otherwise.

### GetAttemptsOk

`func (o *PostDetail) GetAttemptsOk() (*[]PostAttempt, bool)`

GetAttemptsOk returns a tuple with the Attempts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttempts

`func (o *PostDetail) SetAttempts(v []PostAttempt)`

SetAttempts sets Attempts field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


