# MediaListResponseDataInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**Url** | **string** |  | 
**ContentType** | **string** |  | 
**SizeBytes** | **int32** |  | 
**Sha256** | **string** |  | 
**CreatedAt** | **time.Time** |  | 
**ProfileId** | Pointer to **string** |  | [optional] 

## Methods

### NewMediaListResponseDataInner

`func NewMediaListResponseDataInner(id string, url string, contentType string, sizeBytes int32, sha256 string, createdAt time.Time, ) *MediaListResponseDataInner`

NewMediaListResponseDataInner instantiates a new MediaListResponseDataInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMediaListResponseDataInnerWithDefaults

`func NewMediaListResponseDataInnerWithDefaults() *MediaListResponseDataInner`

NewMediaListResponseDataInnerWithDefaults instantiates a new MediaListResponseDataInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *MediaListResponseDataInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *MediaListResponseDataInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *MediaListResponseDataInner) SetId(v string)`

SetId sets Id field to given value.


### GetUrl

`func (o *MediaListResponseDataInner) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *MediaListResponseDataInner) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *MediaListResponseDataInner) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetContentType

`func (o *MediaListResponseDataInner) GetContentType() string`

GetContentType returns the ContentType field if non-nil, zero value otherwise.

### GetContentTypeOk

`func (o *MediaListResponseDataInner) GetContentTypeOk() (*string, bool)`

GetContentTypeOk returns a tuple with the ContentType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentType

`func (o *MediaListResponseDataInner) SetContentType(v string)`

SetContentType sets ContentType field to given value.


### GetSizeBytes

`func (o *MediaListResponseDataInner) GetSizeBytes() int32`

GetSizeBytes returns the SizeBytes field if non-nil, zero value otherwise.

### GetSizeBytesOk

`func (o *MediaListResponseDataInner) GetSizeBytesOk() (*int32, bool)`

GetSizeBytesOk returns a tuple with the SizeBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSizeBytes

`func (o *MediaListResponseDataInner) SetSizeBytes(v int32)`

SetSizeBytes sets SizeBytes field to given value.


### GetSha256

`func (o *MediaListResponseDataInner) GetSha256() string`

GetSha256 returns the Sha256 field if non-nil, zero value otherwise.

### GetSha256Ok

`func (o *MediaListResponseDataInner) GetSha256Ok() (*string, bool)`

GetSha256Ok returns a tuple with the Sha256 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSha256

`func (o *MediaListResponseDataInner) SetSha256(v string)`

SetSha256 sets Sha256 field to given value.


### GetCreatedAt

`func (o *MediaListResponseDataInner) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *MediaListResponseDataInner) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *MediaListResponseDataInner) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetProfileId

`func (o *MediaListResponseDataInner) GetProfileId() string`

GetProfileId returns the ProfileId field if non-nil, zero value otherwise.

### GetProfileIdOk

`func (o *MediaListResponseDataInner) GetProfileIdOk() (*string, bool)`

GetProfileIdOk returns a tuple with the ProfileId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfileId

`func (o *MediaListResponseDataInner) SetProfileId(v string)`

SetProfileId sets ProfileId field to given value.

### HasProfileId

`func (o *MediaListResponseDataInner) HasProfileId() bool`

HasProfileId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


