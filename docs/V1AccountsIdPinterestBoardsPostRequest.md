# V1AccountsIdPinterestBoardsPostRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Description** | Pointer to **string** |  | [optional] 
**Privacy** | Pointer to **string** |  | [optional] 
**SetAsDefault** | Pointer to **bool** | Lift the new board id into &#x60;tokenMetadata.defaultBoardId&#x60;. | [optional] 
**Upsert** | Pointer to **bool** | When true, a duplicate-name response from Pinterest resolves to a 200 with the existing board (&#x60;existing: true&#x60;) instead of a &#x60;platform_rejected&#x60; failure. | [optional] 

## Methods

### NewV1AccountsIdPinterestBoardsPostRequest

`func NewV1AccountsIdPinterestBoardsPostRequest(name string, ) *V1AccountsIdPinterestBoardsPostRequest`

NewV1AccountsIdPinterestBoardsPostRequest instantiates a new V1AccountsIdPinterestBoardsPostRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewV1AccountsIdPinterestBoardsPostRequestWithDefaults

`func NewV1AccountsIdPinterestBoardsPostRequestWithDefaults() *V1AccountsIdPinterestBoardsPostRequest`

NewV1AccountsIdPinterestBoardsPostRequestWithDefaults instantiates a new V1AccountsIdPinterestBoardsPostRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *V1AccountsIdPinterestBoardsPostRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *V1AccountsIdPinterestBoardsPostRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *V1AccountsIdPinterestBoardsPostRequest) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *V1AccountsIdPinterestBoardsPostRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *V1AccountsIdPinterestBoardsPostRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *V1AccountsIdPinterestBoardsPostRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *V1AccountsIdPinterestBoardsPostRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetPrivacy

`func (o *V1AccountsIdPinterestBoardsPostRequest) GetPrivacy() string`

GetPrivacy returns the Privacy field if non-nil, zero value otherwise.

### GetPrivacyOk

`func (o *V1AccountsIdPinterestBoardsPostRequest) GetPrivacyOk() (*string, bool)`

GetPrivacyOk returns a tuple with the Privacy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrivacy

`func (o *V1AccountsIdPinterestBoardsPostRequest) SetPrivacy(v string)`

SetPrivacy sets Privacy field to given value.

### HasPrivacy

`func (o *V1AccountsIdPinterestBoardsPostRequest) HasPrivacy() bool`

HasPrivacy returns a boolean if a field has been set.

### GetSetAsDefault

`func (o *V1AccountsIdPinterestBoardsPostRequest) GetSetAsDefault() bool`

GetSetAsDefault returns the SetAsDefault field if non-nil, zero value otherwise.

### GetSetAsDefaultOk

`func (o *V1AccountsIdPinterestBoardsPostRequest) GetSetAsDefaultOk() (*bool, bool)`

GetSetAsDefaultOk returns a tuple with the SetAsDefault field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSetAsDefault

`func (o *V1AccountsIdPinterestBoardsPostRequest) SetSetAsDefault(v bool)`

SetSetAsDefault sets SetAsDefault field to given value.

### HasSetAsDefault

`func (o *V1AccountsIdPinterestBoardsPostRequest) HasSetAsDefault() bool`

HasSetAsDefault returns a boolean if a field has been set.

### GetUpsert

`func (o *V1AccountsIdPinterestBoardsPostRequest) GetUpsert() bool`

GetUpsert returns the Upsert field if non-nil, zero value otherwise.

### GetUpsertOk

`func (o *V1AccountsIdPinterestBoardsPostRequest) GetUpsertOk() (*bool, bool)`

GetUpsertOk returns a tuple with the Upsert field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpsert

`func (o *V1AccountsIdPinterestBoardsPostRequest) SetUpsert(v bool)`

SetUpsert sets Upsert field to given value.

### HasUpsert

`func (o *V1AccountsIdPinterestBoardsPostRequest) HasUpsert() bool`

HasUpsert returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


