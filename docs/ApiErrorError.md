# ApiErrorError

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | [**ErrorCode**](ErrorCode.md) |  | 
**Message** | **string** | Human-readable summary. Stable enough to log, not stable enough to switch on — switch on &#x60;code&#x60; and &#x60;rule&#x60;. | 
**Rule** | Pointer to **string** | The specific preflight rule or validator that failed (e.g. &#x60;bluesky.text.max_graphemes&#x60;, &#x60;targets.options.platform_mismatch&#x60;). | [optional] 
**Platform** | Pointer to [**Platform**](Platform.md) |  | [optional] 
**PlatformVersion** | Pointer to **string** | Pinned upstream API version the call targeted (e.g. &#x60;graph-v23.0&#x60; for Facebook). | [optional] 
**PlatformResponse** | Pointer to **interface{}** |  | [optional] 
**Remediation** | Pointer to **string** | Actionable next step for the caller — short, imperative. | [optional] 
**DocUrl** | **string** | Link to the docs page for this &#x60;code&#x60;. | 
**RuleUrl** | Pointer to **string** | Link to the docs page for this preflight &#x60;rule&#x60;. Present whenever &#x60;rule&#x60; is set. | [optional] 
**RequestId** | **string** | Per-request correlation id, also echoed in the &#x60;X-Request-Id&#x60; response header. | 
**TraceId** | Pointer to **string** | OpenTelemetry trace id, when tracing is active. | [optional] 

## Methods

### NewApiErrorError

`func NewApiErrorError(code ErrorCode, message string, docUrl string, requestId string, ) *ApiErrorError`

NewApiErrorError instantiates a new ApiErrorError object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApiErrorErrorWithDefaults

`func NewApiErrorErrorWithDefaults() *ApiErrorError`

NewApiErrorErrorWithDefaults instantiates a new ApiErrorError object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCode

`func (o *ApiErrorError) GetCode() ErrorCode`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *ApiErrorError) GetCodeOk() (*ErrorCode, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *ApiErrorError) SetCode(v ErrorCode)`

SetCode sets Code field to given value.


### GetMessage

`func (o *ApiErrorError) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *ApiErrorError) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *ApiErrorError) SetMessage(v string)`

SetMessage sets Message field to given value.


### GetRule

`func (o *ApiErrorError) GetRule() string`

GetRule returns the Rule field if non-nil, zero value otherwise.

### GetRuleOk

`func (o *ApiErrorError) GetRuleOk() (*string, bool)`

GetRuleOk returns a tuple with the Rule field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRule

`func (o *ApiErrorError) SetRule(v string)`

SetRule sets Rule field to given value.

### HasRule

`func (o *ApiErrorError) HasRule() bool`

HasRule returns a boolean if a field has been set.

### GetPlatform

`func (o *ApiErrorError) GetPlatform() Platform`

GetPlatform returns the Platform field if non-nil, zero value otherwise.

### GetPlatformOk

`func (o *ApiErrorError) GetPlatformOk() (*Platform, bool)`

GetPlatformOk returns a tuple with the Platform field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatform

`func (o *ApiErrorError) SetPlatform(v Platform)`

SetPlatform sets Platform field to given value.

### HasPlatform

`func (o *ApiErrorError) HasPlatform() bool`

HasPlatform returns a boolean if a field has been set.

### GetPlatformVersion

`func (o *ApiErrorError) GetPlatformVersion() string`

GetPlatformVersion returns the PlatformVersion field if non-nil, zero value otherwise.

### GetPlatformVersionOk

`func (o *ApiErrorError) GetPlatformVersionOk() (*string, bool)`

GetPlatformVersionOk returns a tuple with the PlatformVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatformVersion

`func (o *ApiErrorError) SetPlatformVersion(v string)`

SetPlatformVersion sets PlatformVersion field to given value.

### HasPlatformVersion

`func (o *ApiErrorError) HasPlatformVersion() bool`

HasPlatformVersion returns a boolean if a field has been set.

### GetPlatformResponse

`func (o *ApiErrorError) GetPlatformResponse() interface{}`

GetPlatformResponse returns the PlatformResponse field if non-nil, zero value otherwise.

### GetPlatformResponseOk

`func (o *ApiErrorError) GetPlatformResponseOk() (*interface{}, bool)`

GetPlatformResponseOk returns a tuple with the PlatformResponse field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatformResponse

`func (o *ApiErrorError) SetPlatformResponse(v interface{})`

SetPlatformResponse sets PlatformResponse field to given value.

### HasPlatformResponse

`func (o *ApiErrorError) HasPlatformResponse() bool`

HasPlatformResponse returns a boolean if a field has been set.

### SetPlatformResponseNil

`func (o *ApiErrorError) SetPlatformResponseNil(b bool)`

 SetPlatformResponseNil sets the value for PlatformResponse to be an explicit nil

### UnsetPlatformResponse
`func (o *ApiErrorError) UnsetPlatformResponse()`

UnsetPlatformResponse ensures that no value is present for PlatformResponse, not even an explicit nil
### GetRemediation

`func (o *ApiErrorError) GetRemediation() string`

GetRemediation returns the Remediation field if non-nil, zero value otherwise.

### GetRemediationOk

`func (o *ApiErrorError) GetRemediationOk() (*string, bool)`

GetRemediationOk returns a tuple with the Remediation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRemediation

`func (o *ApiErrorError) SetRemediation(v string)`

SetRemediation sets Remediation field to given value.

### HasRemediation

`func (o *ApiErrorError) HasRemediation() bool`

HasRemediation returns a boolean if a field has been set.

### GetDocUrl

`func (o *ApiErrorError) GetDocUrl() string`

GetDocUrl returns the DocUrl field if non-nil, zero value otherwise.

### GetDocUrlOk

`func (o *ApiErrorError) GetDocUrlOk() (*string, bool)`

GetDocUrlOk returns a tuple with the DocUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDocUrl

`func (o *ApiErrorError) SetDocUrl(v string)`

SetDocUrl sets DocUrl field to given value.


### GetRuleUrl

`func (o *ApiErrorError) GetRuleUrl() string`

GetRuleUrl returns the RuleUrl field if non-nil, zero value otherwise.

### GetRuleUrlOk

`func (o *ApiErrorError) GetRuleUrlOk() (*string, bool)`

GetRuleUrlOk returns a tuple with the RuleUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuleUrl

`func (o *ApiErrorError) SetRuleUrl(v string)`

SetRuleUrl sets RuleUrl field to given value.

### HasRuleUrl

`func (o *ApiErrorError) HasRuleUrl() bool`

HasRuleUrl returns a boolean if a field has been set.

### GetRequestId

`func (o *ApiErrorError) GetRequestId() string`

GetRequestId returns the RequestId field if non-nil, zero value otherwise.

### GetRequestIdOk

`func (o *ApiErrorError) GetRequestIdOk() (*string, bool)`

GetRequestIdOk returns a tuple with the RequestId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestId

`func (o *ApiErrorError) SetRequestId(v string)`

SetRequestId sets RequestId field to given value.


### GetTraceId

`func (o *ApiErrorError) GetTraceId() string`

GetTraceId returns the TraceId field if non-nil, zero value otherwise.

### GetTraceIdOk

`func (o *ApiErrorError) GetTraceIdOk() (*string, bool)`

GetTraceIdOk returns a tuple with the TraceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTraceId

`func (o *ApiErrorError) SetTraceId(v string)`

SetTraceId sets TraceId field to given value.

### HasTraceId

`func (o *ApiErrorError) HasTraceId() bool`

HasTraceId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


