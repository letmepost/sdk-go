# Account

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**ProfileId** | **string** |  | 
**Platform** | [**Platform**](Platform.md) |  | 
**PlatformAccountId** | **string** | The platform&#39;s own user/account id (e.g. Twitter user id, IG Business id). | 
**DisplayName** | **NullableString** |  | 
**TokenExpiresAt** | Pointer to **NullableTime** |  | [optional] 
**CreatedAt** | **time.Time** |  | 
**UpdatedAt** | **time.Time** |  | 
**Pinterest** | Pointer to [**AccountPinterest**](AccountPinterest.md) |  | [optional] 
**Instagram** | Pointer to [**AccountInstagram**](AccountInstagram.md) |  | [optional] 

## Methods

### NewAccount

`func NewAccount(id string, profileId string, platform Platform, platformAccountId string, displayName NullableString, createdAt time.Time, updatedAt time.Time, ) *Account`

NewAccount instantiates a new Account object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAccountWithDefaults

`func NewAccountWithDefaults() *Account`

NewAccountWithDefaults instantiates a new Account object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *Account) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *Account) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *Account) SetId(v string)`

SetId sets Id field to given value.


### GetProfileId

`func (o *Account) GetProfileId() string`

GetProfileId returns the ProfileId field if non-nil, zero value otherwise.

### GetProfileIdOk

`func (o *Account) GetProfileIdOk() (*string, bool)`

GetProfileIdOk returns a tuple with the ProfileId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfileId

`func (o *Account) SetProfileId(v string)`

SetProfileId sets ProfileId field to given value.


### GetPlatform

`func (o *Account) GetPlatform() Platform`

GetPlatform returns the Platform field if non-nil, zero value otherwise.

### GetPlatformOk

`func (o *Account) GetPlatformOk() (*Platform, bool)`

GetPlatformOk returns a tuple with the Platform field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatform

`func (o *Account) SetPlatform(v Platform)`

SetPlatform sets Platform field to given value.


### GetPlatformAccountId

`func (o *Account) GetPlatformAccountId() string`

GetPlatformAccountId returns the PlatformAccountId field if non-nil, zero value otherwise.

### GetPlatformAccountIdOk

`func (o *Account) GetPlatformAccountIdOk() (*string, bool)`

GetPlatformAccountIdOk returns a tuple with the PlatformAccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatformAccountId

`func (o *Account) SetPlatformAccountId(v string)`

SetPlatformAccountId sets PlatformAccountId field to given value.


### GetDisplayName

`func (o *Account) GetDisplayName() string`

GetDisplayName returns the DisplayName field if non-nil, zero value otherwise.

### GetDisplayNameOk

`func (o *Account) GetDisplayNameOk() (*string, bool)`

GetDisplayNameOk returns a tuple with the DisplayName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplayName

`func (o *Account) SetDisplayName(v string)`

SetDisplayName sets DisplayName field to given value.


### SetDisplayNameNil

`func (o *Account) SetDisplayNameNil(b bool)`

 SetDisplayNameNil sets the value for DisplayName to be an explicit nil

### UnsetDisplayName
`func (o *Account) UnsetDisplayName()`

UnsetDisplayName ensures that no value is present for DisplayName, not even an explicit nil
### GetTokenExpiresAt

`func (o *Account) GetTokenExpiresAt() time.Time`

GetTokenExpiresAt returns the TokenExpiresAt field if non-nil, zero value otherwise.

### GetTokenExpiresAtOk

`func (o *Account) GetTokenExpiresAtOk() (*time.Time, bool)`

GetTokenExpiresAtOk returns a tuple with the TokenExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTokenExpiresAt

`func (o *Account) SetTokenExpiresAt(v time.Time)`

SetTokenExpiresAt sets TokenExpiresAt field to given value.

### HasTokenExpiresAt

`func (o *Account) HasTokenExpiresAt() bool`

HasTokenExpiresAt returns a boolean if a field has been set.

### SetTokenExpiresAtNil

`func (o *Account) SetTokenExpiresAtNil(b bool)`

 SetTokenExpiresAtNil sets the value for TokenExpiresAt to be an explicit nil

### UnsetTokenExpiresAt
`func (o *Account) UnsetTokenExpiresAt()`

UnsetTokenExpiresAt ensures that no value is present for TokenExpiresAt, not even an explicit nil
### GetCreatedAt

`func (o *Account) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *Account) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *Account) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetUpdatedAt

`func (o *Account) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *Account) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *Account) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.


### GetPinterest

`func (o *Account) GetPinterest() AccountPinterest`

GetPinterest returns the Pinterest field if non-nil, zero value otherwise.

### GetPinterestOk

`func (o *Account) GetPinterestOk() (*AccountPinterest, bool)`

GetPinterestOk returns a tuple with the Pinterest field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPinterest

`func (o *Account) SetPinterest(v AccountPinterest)`

SetPinterest sets Pinterest field to given value.

### HasPinterest

`func (o *Account) HasPinterest() bool`

HasPinterest returns a boolean if a field has been set.

### GetInstagram

`func (o *Account) GetInstagram() AccountInstagram`

GetInstagram returns the Instagram field if non-nil, zero value otherwise.

### GetInstagramOk

`func (o *Account) GetInstagramOk() (*AccountInstagram, bool)`

GetInstagramOk returns a tuple with the Instagram field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstagram

`func (o *Account) SetInstagram(v AccountInstagram)`

SetInstagram sets Instagram field to given value.

### HasInstagram

`func (o *Account) HasInstagram() bool`

HasInstagram returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


