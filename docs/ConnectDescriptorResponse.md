# ConnectDescriptorResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Platform** | [**Platform**](Platform.md) |  | 
**State** | **string** | Platform enablement state. &#x60;live&#x60; is production-ready; &#x60;trial&#x60; connects but the upstream is sandboxed or rate-capped; &#x60;pending&#x60; rejects &#x60;connect&#x60; with &#x60;platform_not_enabled&#x60;. | 
**Descriptor** | **map[string]interface{}** | Provider-specific connect descriptor — OAuth URL for OAuth platforms, form schema for credential platforms. | 

## Methods

### NewConnectDescriptorResponse

`func NewConnectDescriptorResponse(platform Platform, state string, descriptor map[string]interface{}, ) *ConnectDescriptorResponse`

NewConnectDescriptorResponse instantiates a new ConnectDescriptorResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewConnectDescriptorResponseWithDefaults

`func NewConnectDescriptorResponseWithDefaults() *ConnectDescriptorResponse`

NewConnectDescriptorResponseWithDefaults instantiates a new ConnectDescriptorResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPlatform

`func (o *ConnectDescriptorResponse) GetPlatform() Platform`

GetPlatform returns the Platform field if non-nil, zero value otherwise.

### GetPlatformOk

`func (o *ConnectDescriptorResponse) GetPlatformOk() (*Platform, bool)`

GetPlatformOk returns a tuple with the Platform field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatform

`func (o *ConnectDescriptorResponse) SetPlatform(v Platform)`

SetPlatform sets Platform field to given value.


### GetState

`func (o *ConnectDescriptorResponse) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *ConnectDescriptorResponse) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *ConnectDescriptorResponse) SetState(v string)`

SetState sets State field to given value.


### GetDescriptor

`func (o *ConnectDescriptorResponse) GetDescriptor() map[string]interface{}`

GetDescriptor returns the Descriptor field if non-nil, zero value otherwise.

### GetDescriptorOk

`func (o *ConnectDescriptorResponse) GetDescriptorOk() (*map[string]interface{}, bool)`

GetDescriptorOk returns a tuple with the Descriptor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescriptor

`func (o *ConnectDescriptorResponse) SetDescriptor(v map[string]interface{})`

SetDescriptor sets Descriptor field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


