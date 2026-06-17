# PostTargetResultError

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | [**ErrorCode**](ErrorCode.md) |  | 
**Message** | **string** |  | 
**Rule** | Pointer to **string** |  | [optional] 
**Remediation** | Pointer to **string** |  | [optional] 
**PlatformResponse** | Pointer to **interface{}** |  | [optional] 

## Methods

### NewPostTargetResultError

`func NewPostTargetResultError(code ErrorCode, message string, ) *PostTargetResultError`

NewPostTargetResultError instantiates a new PostTargetResultError object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPostTargetResultErrorWithDefaults

`func NewPostTargetResultErrorWithDefaults() *PostTargetResultError`

NewPostTargetResultErrorWithDefaults instantiates a new PostTargetResultError object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCode

`func (o *PostTargetResultError) GetCode() ErrorCode`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *PostTargetResultError) GetCodeOk() (*ErrorCode, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *PostTargetResultError) SetCode(v ErrorCode)`

SetCode sets Code field to given value.


### GetMessage

`func (o *PostTargetResultError) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *PostTargetResultError) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *PostTargetResultError) SetMessage(v string)`

SetMessage sets Message field to given value.


### GetRule

`func (o *PostTargetResultError) GetRule() string`

GetRule returns the Rule field if non-nil, zero value otherwise.

### GetRuleOk

`func (o *PostTargetResultError) GetRuleOk() (*string, bool)`

GetRuleOk returns a tuple with the Rule field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRule

`func (o *PostTargetResultError) SetRule(v string)`

SetRule sets Rule field to given value.

### HasRule

`func (o *PostTargetResultError) HasRule() bool`

HasRule returns a boolean if a field has been set.

### GetRemediation

`func (o *PostTargetResultError) GetRemediation() string`

GetRemediation returns the Remediation field if non-nil, zero value otherwise.

### GetRemediationOk

`func (o *PostTargetResultError) GetRemediationOk() (*string, bool)`

GetRemediationOk returns a tuple with the Remediation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRemediation

`func (o *PostTargetResultError) SetRemediation(v string)`

SetRemediation sets Remediation field to given value.

### HasRemediation

`func (o *PostTargetResultError) HasRemediation() bool`

HasRemediation returns a boolean if a field has been set.

### GetPlatformResponse

`func (o *PostTargetResultError) GetPlatformResponse() interface{}`

GetPlatformResponse returns the PlatformResponse field if non-nil, zero value otherwise.

### GetPlatformResponseOk

`func (o *PostTargetResultError) GetPlatformResponseOk() (*interface{}, bool)`

GetPlatformResponseOk returns a tuple with the PlatformResponse field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatformResponse

`func (o *PostTargetResultError) SetPlatformResponse(v interface{})`

SetPlatformResponse sets PlatformResponse field to given value.

### HasPlatformResponse

`func (o *PostTargetResultError) HasPlatformResponse() bool`

HasPlatformResponse returns a boolean if a field has been set.

### SetPlatformResponseNil

`func (o *PostTargetResultError) SetPlatformResponseNil(b bool)`

 SetPlatformResponseNil sets the value for PlatformResponse to be an explicit nil

### UnsetPlatformResponse
`func (o *PostTargetResultError) UnsetPlatformResponse()`

UnsetPlatformResponse ensures that no value is present for PlatformResponse, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


