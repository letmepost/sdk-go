# V1ApiKeysIdDelete200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**RevokedAt** | **time.Time** |  | 

## Methods

### NewV1ApiKeysIdDelete200Response

`func NewV1ApiKeysIdDelete200Response(id string, revokedAt time.Time, ) *V1ApiKeysIdDelete200Response`

NewV1ApiKeysIdDelete200Response instantiates a new V1ApiKeysIdDelete200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewV1ApiKeysIdDelete200ResponseWithDefaults

`func NewV1ApiKeysIdDelete200ResponseWithDefaults() *V1ApiKeysIdDelete200Response`

NewV1ApiKeysIdDelete200ResponseWithDefaults instantiates a new V1ApiKeysIdDelete200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *V1ApiKeysIdDelete200Response) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *V1ApiKeysIdDelete200Response) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *V1ApiKeysIdDelete200Response) SetId(v string)`

SetId sets Id field to given value.


### GetRevokedAt

`func (o *V1ApiKeysIdDelete200Response) GetRevokedAt() time.Time`

GetRevokedAt returns the RevokedAt field if non-nil, zero value otherwise.

### GetRevokedAtOk

`func (o *V1ApiKeysIdDelete200Response) GetRevokedAtOk() (*time.Time, bool)`

GetRevokedAtOk returns a tuple with the RevokedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevokedAt

`func (o *V1ApiKeysIdDelete200Response) SetRevokedAt(v time.Time)`

SetRevokedAt sets RevokedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


