# CreateMediaResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**Url** | **string** |  | 
**ContentType** | **string** |  | 
**SizeBytes** | **int32** |  | 
**Sha256** | **string** |  | 
**CreatedAt** | **time.Time** |  | 

## Methods

### NewCreateMediaResponse

`func NewCreateMediaResponse(id string, url string, contentType string, sizeBytes int32, sha256 string, createdAt time.Time, ) *CreateMediaResponse`

NewCreateMediaResponse instantiates a new CreateMediaResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateMediaResponseWithDefaults

`func NewCreateMediaResponseWithDefaults() *CreateMediaResponse`

NewCreateMediaResponseWithDefaults instantiates a new CreateMediaResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *CreateMediaResponse) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CreateMediaResponse) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CreateMediaResponse) SetId(v string)`

SetId sets Id field to given value.


### GetUrl

`func (o *CreateMediaResponse) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *CreateMediaResponse) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *CreateMediaResponse) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetContentType

`func (o *CreateMediaResponse) GetContentType() string`

GetContentType returns the ContentType field if non-nil, zero value otherwise.

### GetContentTypeOk

`func (o *CreateMediaResponse) GetContentTypeOk() (*string, bool)`

GetContentTypeOk returns a tuple with the ContentType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentType

`func (o *CreateMediaResponse) SetContentType(v string)`

SetContentType sets ContentType field to given value.


### GetSizeBytes

`func (o *CreateMediaResponse) GetSizeBytes() int32`

GetSizeBytes returns the SizeBytes field if non-nil, zero value otherwise.

### GetSizeBytesOk

`func (o *CreateMediaResponse) GetSizeBytesOk() (*int32, bool)`

GetSizeBytesOk returns a tuple with the SizeBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSizeBytes

`func (o *CreateMediaResponse) SetSizeBytes(v int32)`

SetSizeBytes sets SizeBytes field to given value.


### GetSha256

`func (o *CreateMediaResponse) GetSha256() string`

GetSha256 returns the Sha256 field if non-nil, zero value otherwise.

### GetSha256Ok

`func (o *CreateMediaResponse) GetSha256Ok() (*string, bool)`

GetSha256Ok returns a tuple with the Sha256 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSha256

`func (o *CreateMediaResponse) SetSha256(v string)`

SetSha256 sets Sha256 field to given value.


### GetCreatedAt

`func (o *CreateMediaResponse) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *CreateMediaResponse) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *CreateMediaResponse) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


