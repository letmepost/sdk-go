# TestWebhookDeliveryRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to [**WebhookEventType**](WebhookEventType.md) |  | [optional] 
**Data** | Pointer to **interface{}** |  | [optional] 

## Methods

### NewTestWebhookDeliveryRequest

`func NewTestWebhookDeliveryRequest() *TestWebhookDeliveryRequest`

NewTestWebhookDeliveryRequest instantiates a new TestWebhookDeliveryRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTestWebhookDeliveryRequestWithDefaults

`func NewTestWebhookDeliveryRequestWithDefaults() *TestWebhookDeliveryRequest`

NewTestWebhookDeliveryRequestWithDefaults instantiates a new TestWebhookDeliveryRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *TestWebhookDeliveryRequest) GetType() WebhookEventType`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *TestWebhookDeliveryRequest) GetTypeOk() (*WebhookEventType, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *TestWebhookDeliveryRequest) SetType(v WebhookEventType)`

SetType sets Type field to given value.

### HasType

`func (o *TestWebhookDeliveryRequest) HasType() bool`

HasType returns a boolean if a field has been set.

### GetData

`func (o *TestWebhookDeliveryRequest) GetData() interface{}`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *TestWebhookDeliveryRequest) GetDataOk() (*interface{}, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *TestWebhookDeliveryRequest) SetData(v interface{})`

SetData sets Data field to given value.

### HasData

`func (o *TestWebhookDeliveryRequest) HasData() bool`

HasData returns a boolean if a field has been set.

### SetDataNil

`func (o *TestWebhookDeliveryRequest) SetDataNil(b bool)`

 SetDataNil sets the value for Data to be an explicit nil

### UnsetData
`func (o *TestWebhookDeliveryRequest) UnsetData()`

UnsetData ensures that no value is present for Data, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


