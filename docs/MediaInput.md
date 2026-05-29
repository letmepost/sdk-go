# MediaInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Kind** | **string** |  | 
**AltText** | Pointer to **string** | Per-platform alt-text caps apply (e.g. Bluesky 2000, Twitter 1000). | [optional] 
**MediaId** | Pointer to **string** | References a previous &#x60;POST /v1/media&#x60; upload. Preferred for production — bytes already live on our CDN. | [optional] 
**Url** | Pointer to **string** | Public URL we fetch from your CDN at publish time. Must respond 200 to anonymous GET. | [optional] 
**BytesBase64** | Pointer to **string** | Inline base64. Convenient for tiny images and tests; use &#x60;POST /v1/media&#x60; for anything substantial. | [optional] 

## Methods

### NewMediaInput

`func NewMediaInput(kind string, ) *MediaInput`

NewMediaInput instantiates a new MediaInput object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMediaInputWithDefaults

`func NewMediaInputWithDefaults() *MediaInput`

NewMediaInputWithDefaults instantiates a new MediaInput object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKind

`func (o *MediaInput) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *MediaInput) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *MediaInput) SetKind(v string)`

SetKind sets Kind field to given value.


### GetAltText

`func (o *MediaInput) GetAltText() string`

GetAltText returns the AltText field if non-nil, zero value otherwise.

### GetAltTextOk

`func (o *MediaInput) GetAltTextOk() (*string, bool)`

GetAltTextOk returns a tuple with the AltText field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAltText

`func (o *MediaInput) SetAltText(v string)`

SetAltText sets AltText field to given value.

### HasAltText

`func (o *MediaInput) HasAltText() bool`

HasAltText returns a boolean if a field has been set.

### GetMediaId

`func (o *MediaInput) GetMediaId() string`

GetMediaId returns the MediaId field if non-nil, zero value otherwise.

### GetMediaIdOk

`func (o *MediaInput) GetMediaIdOk() (*string, bool)`

GetMediaIdOk returns a tuple with the MediaId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMediaId

`func (o *MediaInput) SetMediaId(v string)`

SetMediaId sets MediaId field to given value.

### HasMediaId

`func (o *MediaInput) HasMediaId() bool`

HasMediaId returns a boolean if a field has been set.

### GetUrl

`func (o *MediaInput) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *MediaInput) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *MediaInput) SetUrl(v string)`

SetUrl sets Url field to given value.

### HasUrl

`func (o *MediaInput) HasUrl() bool`

HasUrl returns a boolean if a field has been set.

### GetBytesBase64

`func (o *MediaInput) GetBytesBase64() string`

GetBytesBase64 returns the BytesBase64 field if non-nil, zero value otherwise.

### GetBytesBase64Ok

`func (o *MediaInput) GetBytesBase64Ok() (*string, bool)`

GetBytesBase64Ok returns a tuple with the BytesBase64 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBytesBase64

`func (o *MediaInput) SetBytesBase64(v string)`

SetBytesBase64 sets BytesBase64 field to given value.

### HasBytesBase64

`func (o *MediaInput) HasBytesBase64() bool`

HasBytesBase64 returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


