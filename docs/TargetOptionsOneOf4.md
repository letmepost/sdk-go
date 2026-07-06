# TargetOptionsOneOf4

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Platform** | **string** |  | 
**ReplyToUri** | Pointer to **string** | AT-URI of the post being replied to. Must be sent together with &#x60;replyToCid&#x60; (a strong ref to the parent). | [optional] 
**ReplyToCid** | Pointer to **string** | CID of the post being replied to. Must be sent together with &#x60;replyToUri&#x60;. | [optional] 
**ReplyRootUri** | Pointer to **string** | AT-URI of the thread root. Must be sent together with &#x60;replyRootCid&#x60; and requires &#x60;replyToUri&#x60; + &#x60;replyToCid&#x60;. Omit to reply to a top-level post — root defaults to the parent. | [optional] 
**ReplyRootCid** | Pointer to **string** | CID of the thread root. Must be sent together with &#x60;replyRootUri&#x60;. | [optional] 

## Methods

### NewTargetOptionsOneOf4

`func NewTargetOptionsOneOf4(platform string, ) *TargetOptionsOneOf4`

NewTargetOptionsOneOf4 instantiates a new TargetOptionsOneOf4 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTargetOptionsOneOf4WithDefaults

`func NewTargetOptionsOneOf4WithDefaults() *TargetOptionsOneOf4`

NewTargetOptionsOneOf4WithDefaults instantiates a new TargetOptionsOneOf4 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPlatform

`func (o *TargetOptionsOneOf4) GetPlatform() string`

GetPlatform returns the Platform field if non-nil, zero value otherwise.

### GetPlatformOk

`func (o *TargetOptionsOneOf4) GetPlatformOk() (*string, bool)`

GetPlatformOk returns a tuple with the Platform field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatform

`func (o *TargetOptionsOneOf4) SetPlatform(v string)`

SetPlatform sets Platform field to given value.


### GetReplyToUri

`func (o *TargetOptionsOneOf4) GetReplyToUri() string`

GetReplyToUri returns the ReplyToUri field if non-nil, zero value otherwise.

### GetReplyToUriOk

`func (o *TargetOptionsOneOf4) GetReplyToUriOk() (*string, bool)`

GetReplyToUriOk returns a tuple with the ReplyToUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplyToUri

`func (o *TargetOptionsOneOf4) SetReplyToUri(v string)`

SetReplyToUri sets ReplyToUri field to given value.

### HasReplyToUri

`func (o *TargetOptionsOneOf4) HasReplyToUri() bool`

HasReplyToUri returns a boolean if a field has been set.

### GetReplyToCid

`func (o *TargetOptionsOneOf4) GetReplyToCid() string`

GetReplyToCid returns the ReplyToCid field if non-nil, zero value otherwise.

### GetReplyToCidOk

`func (o *TargetOptionsOneOf4) GetReplyToCidOk() (*string, bool)`

GetReplyToCidOk returns a tuple with the ReplyToCid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplyToCid

`func (o *TargetOptionsOneOf4) SetReplyToCid(v string)`

SetReplyToCid sets ReplyToCid field to given value.

### HasReplyToCid

`func (o *TargetOptionsOneOf4) HasReplyToCid() bool`

HasReplyToCid returns a boolean if a field has been set.

### GetReplyRootUri

`func (o *TargetOptionsOneOf4) GetReplyRootUri() string`

GetReplyRootUri returns the ReplyRootUri field if non-nil, zero value otherwise.

### GetReplyRootUriOk

`func (o *TargetOptionsOneOf4) GetReplyRootUriOk() (*string, bool)`

GetReplyRootUriOk returns a tuple with the ReplyRootUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplyRootUri

`func (o *TargetOptionsOneOf4) SetReplyRootUri(v string)`

SetReplyRootUri sets ReplyRootUri field to given value.

### HasReplyRootUri

`func (o *TargetOptionsOneOf4) HasReplyRootUri() bool`

HasReplyRootUri returns a boolean if a field has been set.

### GetReplyRootCid

`func (o *TargetOptionsOneOf4) GetReplyRootCid() string`

GetReplyRootCid returns the ReplyRootCid field if non-nil, zero value otherwise.

### GetReplyRootCidOk

`func (o *TargetOptionsOneOf4) GetReplyRootCidOk() (*string, bool)`

GetReplyRootCidOk returns a tuple with the ReplyRootCid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplyRootCid

`func (o *TargetOptionsOneOf4) SetReplyRootCid(v string)`

SetReplyRootCid sets ReplyRootCid field to given value.

### HasReplyRootCid

`func (o *TargetOptionsOneOf4) HasReplyRootCid() bool`

HasReplyRootCid returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


