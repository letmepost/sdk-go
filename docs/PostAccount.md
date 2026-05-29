# PostAccount

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**Platform** | [**Platform**](Platform.md) |  | 
**PlatformAccountId** | **string** |  | 
**DisplayName** | **NullableString** |  | 

## Methods

### NewPostAccount

`func NewPostAccount(id string, platform Platform, platformAccountId string, displayName NullableString, ) *PostAccount`

NewPostAccount instantiates a new PostAccount object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPostAccountWithDefaults

`func NewPostAccountWithDefaults() *PostAccount`

NewPostAccountWithDefaults instantiates a new PostAccount object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *PostAccount) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *PostAccount) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *PostAccount) SetId(v string)`

SetId sets Id field to given value.


### GetPlatform

`func (o *PostAccount) GetPlatform() Platform`

GetPlatform returns the Platform field if non-nil, zero value otherwise.

### GetPlatformOk

`func (o *PostAccount) GetPlatformOk() (*Platform, bool)`

GetPlatformOk returns a tuple with the Platform field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatform

`func (o *PostAccount) SetPlatform(v Platform)`

SetPlatform sets Platform field to given value.


### GetPlatformAccountId

`func (o *PostAccount) GetPlatformAccountId() string`

GetPlatformAccountId returns the PlatformAccountId field if non-nil, zero value otherwise.

### GetPlatformAccountIdOk

`func (o *PostAccount) GetPlatformAccountIdOk() (*string, bool)`

GetPlatformAccountIdOk returns a tuple with the PlatformAccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatformAccountId

`func (o *PostAccount) SetPlatformAccountId(v string)`

SetPlatformAccountId sets PlatformAccountId field to given value.


### GetDisplayName

`func (o *PostAccount) GetDisplayName() string`

GetDisplayName returns the DisplayName field if non-nil, zero value otherwise.

### GetDisplayNameOk

`func (o *PostAccount) GetDisplayNameOk() (*string, bool)`

GetDisplayNameOk returns a tuple with the DisplayName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplayName

`func (o *PostAccount) SetDisplayName(v string)`

SetDisplayName sets DisplayName field to given value.


### SetDisplayNameNil

`func (o *PostAccount) SetDisplayNameNil(b bool)`

 SetDisplayNameNil sets the value for DisplayName to be an explicit nil

### UnsetDisplayName
`func (o *PostAccount) UnsetDisplayName()`

UnsetDisplayName ensures that no value is present for DisplayName, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


