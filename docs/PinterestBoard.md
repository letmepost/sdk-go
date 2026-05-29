# PinterestBoard

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**Name** | **string** |  | 
**Privacy** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewPinterestBoard

`func NewPinterestBoard(id string, name string, ) *PinterestBoard`

NewPinterestBoard instantiates a new PinterestBoard object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPinterestBoardWithDefaults

`func NewPinterestBoardWithDefaults() *PinterestBoard`

NewPinterestBoardWithDefaults instantiates a new PinterestBoard object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *PinterestBoard) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *PinterestBoard) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *PinterestBoard) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *PinterestBoard) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PinterestBoard) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PinterestBoard) SetName(v string)`

SetName sets Name field to given value.


### GetPrivacy

`func (o *PinterestBoard) GetPrivacy() string`

GetPrivacy returns the Privacy field if non-nil, zero value otherwise.

### GetPrivacyOk

`func (o *PinterestBoard) GetPrivacyOk() (*string, bool)`

GetPrivacyOk returns a tuple with the Privacy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrivacy

`func (o *PinterestBoard) SetPrivacy(v string)`

SetPrivacy sets Privacy field to given value.

### HasPrivacy

`func (o *PinterestBoard) HasPrivacy() bool`

HasPrivacy returns a boolean if a field has been set.

### SetPrivacyNil

`func (o *PinterestBoard) SetPrivacyNil(b bool)`

 SetPrivacyNil sets the value for Privacy to be an explicit nil

### UnsetPrivacy
`func (o *PinterestBoard) UnsetPrivacy()`

UnsetPrivacy ensures that no value is present for Privacy, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


