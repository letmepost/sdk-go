# TestWebhookDeliveryResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Delivered** | **bool** |  | 
**Status** | **NullableInt32** |  | 
**DurationMs** | **int32** |  | 
**ResponseBody** | Pointer to **NullableString** |  | [optional] 
**DeliveryId** | **string** |  | 
**NonRetryable** | Pointer to **bool** |  | [optional] 
**ErrorName** | Pointer to **NullableString** |  | [optional] 
**SentEvent** | **map[string]interface{}** |  | 

## Methods

### NewTestWebhookDeliveryResponse

`func NewTestWebhookDeliveryResponse(delivered bool, status NullableInt32, durationMs int32, deliveryId string, sentEvent map[string]interface{}, ) *TestWebhookDeliveryResponse`

NewTestWebhookDeliveryResponse instantiates a new TestWebhookDeliveryResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTestWebhookDeliveryResponseWithDefaults

`func NewTestWebhookDeliveryResponseWithDefaults() *TestWebhookDeliveryResponse`

NewTestWebhookDeliveryResponseWithDefaults instantiates a new TestWebhookDeliveryResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDelivered

`func (o *TestWebhookDeliveryResponse) GetDelivered() bool`

GetDelivered returns the Delivered field if non-nil, zero value otherwise.

### GetDeliveredOk

`func (o *TestWebhookDeliveryResponse) GetDeliveredOk() (*bool, bool)`

GetDeliveredOk returns a tuple with the Delivered field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDelivered

`func (o *TestWebhookDeliveryResponse) SetDelivered(v bool)`

SetDelivered sets Delivered field to given value.


### GetStatus

`func (o *TestWebhookDeliveryResponse) GetStatus() int32`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *TestWebhookDeliveryResponse) GetStatusOk() (*int32, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *TestWebhookDeliveryResponse) SetStatus(v int32)`

SetStatus sets Status field to given value.


### SetStatusNil

`func (o *TestWebhookDeliveryResponse) SetStatusNil(b bool)`

 SetStatusNil sets the value for Status to be an explicit nil

### UnsetStatus
`func (o *TestWebhookDeliveryResponse) UnsetStatus()`

UnsetStatus ensures that no value is present for Status, not even an explicit nil
### GetDurationMs

`func (o *TestWebhookDeliveryResponse) GetDurationMs() int32`

GetDurationMs returns the DurationMs field if non-nil, zero value otherwise.

### GetDurationMsOk

`func (o *TestWebhookDeliveryResponse) GetDurationMsOk() (*int32, bool)`

GetDurationMsOk returns a tuple with the DurationMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationMs

`func (o *TestWebhookDeliveryResponse) SetDurationMs(v int32)`

SetDurationMs sets DurationMs field to given value.


### GetResponseBody

`func (o *TestWebhookDeliveryResponse) GetResponseBody() string`

GetResponseBody returns the ResponseBody field if non-nil, zero value otherwise.

### GetResponseBodyOk

`func (o *TestWebhookDeliveryResponse) GetResponseBodyOk() (*string, bool)`

GetResponseBodyOk returns a tuple with the ResponseBody field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResponseBody

`func (o *TestWebhookDeliveryResponse) SetResponseBody(v string)`

SetResponseBody sets ResponseBody field to given value.

### HasResponseBody

`func (o *TestWebhookDeliveryResponse) HasResponseBody() bool`

HasResponseBody returns a boolean if a field has been set.

### SetResponseBodyNil

`func (o *TestWebhookDeliveryResponse) SetResponseBodyNil(b bool)`

 SetResponseBodyNil sets the value for ResponseBody to be an explicit nil

### UnsetResponseBody
`func (o *TestWebhookDeliveryResponse) UnsetResponseBody()`

UnsetResponseBody ensures that no value is present for ResponseBody, not even an explicit nil
### GetDeliveryId

`func (o *TestWebhookDeliveryResponse) GetDeliveryId() string`

GetDeliveryId returns the DeliveryId field if non-nil, zero value otherwise.

### GetDeliveryIdOk

`func (o *TestWebhookDeliveryResponse) GetDeliveryIdOk() (*string, bool)`

GetDeliveryIdOk returns a tuple with the DeliveryId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeliveryId

`func (o *TestWebhookDeliveryResponse) SetDeliveryId(v string)`

SetDeliveryId sets DeliveryId field to given value.


### GetNonRetryable

`func (o *TestWebhookDeliveryResponse) GetNonRetryable() bool`

GetNonRetryable returns the NonRetryable field if non-nil, zero value otherwise.

### GetNonRetryableOk

`func (o *TestWebhookDeliveryResponse) GetNonRetryableOk() (*bool, bool)`

GetNonRetryableOk returns a tuple with the NonRetryable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNonRetryable

`func (o *TestWebhookDeliveryResponse) SetNonRetryable(v bool)`

SetNonRetryable sets NonRetryable field to given value.

### HasNonRetryable

`func (o *TestWebhookDeliveryResponse) HasNonRetryable() bool`

HasNonRetryable returns a boolean if a field has been set.

### GetErrorName

`func (o *TestWebhookDeliveryResponse) GetErrorName() string`

GetErrorName returns the ErrorName field if non-nil, zero value otherwise.

### GetErrorNameOk

`func (o *TestWebhookDeliveryResponse) GetErrorNameOk() (*string, bool)`

GetErrorNameOk returns a tuple with the ErrorName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrorName

`func (o *TestWebhookDeliveryResponse) SetErrorName(v string)`

SetErrorName sets ErrorName field to given value.

### HasErrorName

`func (o *TestWebhookDeliveryResponse) HasErrorName() bool`

HasErrorName returns a boolean if a field has been set.

### SetErrorNameNil

`func (o *TestWebhookDeliveryResponse) SetErrorNameNil(b bool)`

 SetErrorNameNil sets the value for ErrorName to be an explicit nil

### UnsetErrorName
`func (o *TestWebhookDeliveryResponse) UnsetErrorName()`

UnsetErrorName ensures that no value is present for ErrorName, not even an explicit nil
### GetSentEvent

`func (o *TestWebhookDeliveryResponse) GetSentEvent() map[string]interface{}`

GetSentEvent returns the SentEvent field if non-nil, zero value otherwise.

### GetSentEventOk

`func (o *TestWebhookDeliveryResponse) GetSentEventOk() (*map[string]interface{}, bool)`

GetSentEventOk returns a tuple with the SentEvent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSentEvent

`func (o *TestWebhookDeliveryResponse) SetSentEvent(v map[string]interface{})`

SetSentEvent sets SentEvent field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


