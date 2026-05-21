# TargetOptionsOneOf

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Platform** | **string** |  | 
**ReplyToTweetId** | Pointer to **string** | Reply under this tweet id. | [optional] 
**QuoteTweetId** | Pointer to **string** | Quote this tweet id. Mutually exclusive with &#x60;replyToTweetId&#x60; — X rejects tweets that combine the two. | [optional] 

## Methods

### NewTargetOptionsOneOf

`func NewTargetOptionsOneOf(platform string, ) *TargetOptionsOneOf`

NewTargetOptionsOneOf instantiates a new TargetOptionsOneOf object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTargetOptionsOneOfWithDefaults

`func NewTargetOptionsOneOfWithDefaults() *TargetOptionsOneOf`

NewTargetOptionsOneOfWithDefaults instantiates a new TargetOptionsOneOf object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPlatform

`func (o *TargetOptionsOneOf) GetPlatform() string`

GetPlatform returns the Platform field if non-nil, zero value otherwise.

### GetPlatformOk

`func (o *TargetOptionsOneOf) GetPlatformOk() (*string, bool)`

GetPlatformOk returns a tuple with the Platform field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatform

`func (o *TargetOptionsOneOf) SetPlatform(v string)`

SetPlatform sets Platform field to given value.


### GetReplyToTweetId

`func (o *TargetOptionsOneOf) GetReplyToTweetId() string`

GetReplyToTweetId returns the ReplyToTweetId field if non-nil, zero value otherwise.

### GetReplyToTweetIdOk

`func (o *TargetOptionsOneOf) GetReplyToTweetIdOk() (*string, bool)`

GetReplyToTweetIdOk returns a tuple with the ReplyToTweetId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplyToTweetId

`func (o *TargetOptionsOneOf) SetReplyToTweetId(v string)`

SetReplyToTweetId sets ReplyToTweetId field to given value.

### HasReplyToTweetId

`func (o *TargetOptionsOneOf) HasReplyToTweetId() bool`

HasReplyToTweetId returns a boolean if a field has been set.

### GetQuoteTweetId

`func (o *TargetOptionsOneOf) GetQuoteTweetId() string`

GetQuoteTweetId returns the QuoteTweetId field if non-nil, zero value otherwise.

### GetQuoteTweetIdOk

`func (o *TargetOptionsOneOf) GetQuoteTweetIdOk() (*string, bool)`

GetQuoteTweetIdOk returns a tuple with the QuoteTweetId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuoteTweetId

`func (o *TargetOptionsOneOf) SetQuoteTweetId(v string)`

SetQuoteTweetId sets QuoteTweetId field to given value.

### HasQuoteTweetId

`func (o *TargetOptionsOneOf) HasQuoteTweetId() bool`

HasQuoteTweetId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


