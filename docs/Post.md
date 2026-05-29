# Post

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
**ScheduledAt** | **NullableTime** |  | 
**PublishedAt** | **NullableTime** |  | 
**PlatformUri** | **NullableString** |  | 
**PlatformCid** | **NullableString** |  | 
**Error** | Pointer to **interface{}** |  | [optional] 
**CreatedAt** | **time.Time** |  | 
**UpdatedAt** | **time.Time** |  | 

## Methods

### NewPost

`func NewPost(id string, profileId string, accountId string, account PostAccount, platform Platform, status PostStatus, text string, mediaRefs []interface{}, scheduledAt NullableTime, publishedAt NullableTime, platformUri NullableString, platformCid NullableString, createdAt time.Time, updatedAt time.Time, ) *Post`

NewPost instantiates a new Post object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPostWithDefaults

`func NewPostWithDefaults() *Post`

NewPostWithDefaults instantiates a new Post object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *Post) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *Post) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *Post) SetId(v string)`

SetId sets Id field to given value.


### GetProfileId

`func (o *Post) GetProfileId() string`

GetProfileId returns the ProfileId field if non-nil, zero value otherwise.

### GetProfileIdOk

`func (o *Post) GetProfileIdOk() (*string, bool)`

GetProfileIdOk returns a tuple with the ProfileId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfileId

`func (o *Post) SetProfileId(v string)`

SetProfileId sets ProfileId field to given value.


### GetAccountId

`func (o *Post) GetAccountId() string`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *Post) GetAccountIdOk() (*string, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *Post) SetAccountId(v string)`

SetAccountId sets AccountId field to given value.


### GetAccount

`func (o *Post) GetAccount() PostAccount`

GetAccount returns the Account field if non-nil, zero value otherwise.

### GetAccountOk

`func (o *Post) GetAccountOk() (*PostAccount, bool)`

GetAccountOk returns a tuple with the Account field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccount

`func (o *Post) SetAccount(v PostAccount)`

SetAccount sets Account field to given value.


### GetPlatform

`func (o *Post) GetPlatform() Platform`

GetPlatform returns the Platform field if non-nil, zero value otherwise.

### GetPlatformOk

`func (o *Post) GetPlatformOk() (*Platform, bool)`

GetPlatformOk returns a tuple with the Platform field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatform

`func (o *Post) SetPlatform(v Platform)`

SetPlatform sets Platform field to given value.


### GetStatus

`func (o *Post) GetStatus() PostStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *Post) GetStatusOk() (*PostStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *Post) SetStatus(v PostStatus)`

SetStatus sets Status field to given value.


### GetText

`func (o *Post) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *Post) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *Post) SetText(v string)`

SetText sets Text field to given value.


### GetMediaRefs

`func (o *Post) GetMediaRefs() []interface{}`

GetMediaRefs returns the MediaRefs field if non-nil, zero value otherwise.

### GetMediaRefsOk

`func (o *Post) GetMediaRefsOk() (*[]interface{}, bool)`

GetMediaRefsOk returns a tuple with the MediaRefs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMediaRefs

`func (o *Post) SetMediaRefs(v []interface{})`

SetMediaRefs sets MediaRefs field to given value.


### GetScheduledAt

`func (o *Post) GetScheduledAt() time.Time`

GetScheduledAt returns the ScheduledAt field if non-nil, zero value otherwise.

### GetScheduledAtOk

`func (o *Post) GetScheduledAtOk() (*time.Time, bool)`

GetScheduledAtOk returns a tuple with the ScheduledAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScheduledAt

`func (o *Post) SetScheduledAt(v time.Time)`

SetScheduledAt sets ScheduledAt field to given value.


### SetScheduledAtNil

`func (o *Post) SetScheduledAtNil(b bool)`

 SetScheduledAtNil sets the value for ScheduledAt to be an explicit nil

### UnsetScheduledAt
`func (o *Post) UnsetScheduledAt()`

UnsetScheduledAt ensures that no value is present for ScheduledAt, not even an explicit nil
### GetPublishedAt

`func (o *Post) GetPublishedAt() time.Time`

GetPublishedAt returns the PublishedAt field if non-nil, zero value otherwise.

### GetPublishedAtOk

`func (o *Post) GetPublishedAtOk() (*time.Time, bool)`

GetPublishedAtOk returns a tuple with the PublishedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublishedAt

`func (o *Post) SetPublishedAt(v time.Time)`

SetPublishedAt sets PublishedAt field to given value.


### SetPublishedAtNil

`func (o *Post) SetPublishedAtNil(b bool)`

 SetPublishedAtNil sets the value for PublishedAt to be an explicit nil

### UnsetPublishedAt
`func (o *Post) UnsetPublishedAt()`

UnsetPublishedAt ensures that no value is present for PublishedAt, not even an explicit nil
### GetPlatformUri

`func (o *Post) GetPlatformUri() string`

GetPlatformUri returns the PlatformUri field if non-nil, zero value otherwise.

### GetPlatformUriOk

`func (o *Post) GetPlatformUriOk() (*string, bool)`

GetPlatformUriOk returns a tuple with the PlatformUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatformUri

`func (o *Post) SetPlatformUri(v string)`

SetPlatformUri sets PlatformUri field to given value.


### SetPlatformUriNil

`func (o *Post) SetPlatformUriNil(b bool)`

 SetPlatformUriNil sets the value for PlatformUri to be an explicit nil

### UnsetPlatformUri
`func (o *Post) UnsetPlatformUri()`

UnsetPlatformUri ensures that no value is present for PlatformUri, not even an explicit nil
### GetPlatformCid

`func (o *Post) GetPlatformCid() string`

GetPlatformCid returns the PlatformCid field if non-nil, zero value otherwise.

### GetPlatformCidOk

`func (o *Post) GetPlatformCidOk() (*string, bool)`

GetPlatformCidOk returns a tuple with the PlatformCid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatformCid

`func (o *Post) SetPlatformCid(v string)`

SetPlatformCid sets PlatformCid field to given value.


### SetPlatformCidNil

`func (o *Post) SetPlatformCidNil(b bool)`

 SetPlatformCidNil sets the value for PlatformCid to be an explicit nil

### UnsetPlatformCid
`func (o *Post) UnsetPlatformCid()`

UnsetPlatformCid ensures that no value is present for PlatformCid, not even an explicit nil
### GetError

`func (o *Post) GetError() interface{}`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *Post) GetErrorOk() (*interface{}, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *Post) SetError(v interface{})`

SetError sets Error field to given value.

### HasError

`func (o *Post) HasError() bool`

HasError returns a boolean if a field has been set.

### SetErrorNil

`func (o *Post) SetErrorNil(b bool)`

 SetErrorNil sets the value for Error to be an explicit nil

### UnsetError
`func (o *Post) UnsetError()`

UnsetError ensures that no value is present for Error, not even an explicit nil
### GetCreatedAt

`func (o *Post) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *Post) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *Post) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetUpdatedAt

`func (o *Post) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *Post) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *Post) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


