# TargetOptions

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Platform** | **string** |  | 
**ReplyToTweetId** | Pointer to **string** | Reply under this tweet id. | [optional] 
**QuoteTweetId** | Pointer to **string** | Quote this tweet id. Mutually exclusive with &#x60;replyToTweetId&#x60; — X rejects tweets that combine the two. | [optional] 
**BoardId** | Pointer to **string** | Pinterest board to pin to. Falls back to the account&#39;s default board when omitted. | [optional] 
**DestinationUrl** | Pointer to **string** | Outbound link attached to the pin. | [optional] 
**Title** | Pointer to **string** |  | [optional] 
**CoverImageUrl** | Pointer to **string** | Cover image URL for video pins. | [optional] 
**ReplyToId** | Pointer to **string** | Threads thread id to reply under. | [optional] 

## Methods

### NewTargetOptions

`func NewTargetOptions(platform string, ) *TargetOptions`

NewTargetOptions instantiates a new TargetOptions object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTargetOptionsWithDefaults

`func NewTargetOptionsWithDefaults() *TargetOptions`

NewTargetOptionsWithDefaults instantiates a new TargetOptions object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPlatform

`func (o *TargetOptions) GetPlatform() string`

GetPlatform returns the Platform field if non-nil, zero value otherwise.

### GetPlatformOk

`func (o *TargetOptions) GetPlatformOk() (*string, bool)`

GetPlatformOk returns a tuple with the Platform field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatform

`func (o *TargetOptions) SetPlatform(v string)`

SetPlatform sets Platform field to given value.


### GetReplyToTweetId

`func (o *TargetOptions) GetReplyToTweetId() string`

GetReplyToTweetId returns the ReplyToTweetId field if non-nil, zero value otherwise.

### GetReplyToTweetIdOk

`func (o *TargetOptions) GetReplyToTweetIdOk() (*string, bool)`

GetReplyToTweetIdOk returns a tuple with the ReplyToTweetId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplyToTweetId

`func (o *TargetOptions) SetReplyToTweetId(v string)`

SetReplyToTweetId sets ReplyToTweetId field to given value.

### HasReplyToTweetId

`func (o *TargetOptions) HasReplyToTweetId() bool`

HasReplyToTweetId returns a boolean if a field has been set.

### GetQuoteTweetId

`func (o *TargetOptions) GetQuoteTweetId() string`

GetQuoteTweetId returns the QuoteTweetId field if non-nil, zero value otherwise.

### GetQuoteTweetIdOk

`func (o *TargetOptions) GetQuoteTweetIdOk() (*string, bool)`

GetQuoteTweetIdOk returns a tuple with the QuoteTweetId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuoteTweetId

`func (o *TargetOptions) SetQuoteTweetId(v string)`

SetQuoteTweetId sets QuoteTweetId field to given value.

### HasQuoteTweetId

`func (o *TargetOptions) HasQuoteTweetId() bool`

HasQuoteTweetId returns a boolean if a field has been set.

### GetBoardId

`func (o *TargetOptions) GetBoardId() string`

GetBoardId returns the BoardId field if non-nil, zero value otherwise.

### GetBoardIdOk

`func (o *TargetOptions) GetBoardIdOk() (*string, bool)`

GetBoardIdOk returns a tuple with the BoardId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBoardId

`func (o *TargetOptions) SetBoardId(v string)`

SetBoardId sets BoardId field to given value.

### HasBoardId

`func (o *TargetOptions) HasBoardId() bool`

HasBoardId returns a boolean if a field has been set.

### GetDestinationUrl

`func (o *TargetOptions) GetDestinationUrl() string`

GetDestinationUrl returns the DestinationUrl field if non-nil, zero value otherwise.

### GetDestinationUrlOk

`func (o *TargetOptions) GetDestinationUrlOk() (*string, bool)`

GetDestinationUrlOk returns a tuple with the DestinationUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationUrl

`func (o *TargetOptions) SetDestinationUrl(v string)`

SetDestinationUrl sets DestinationUrl field to given value.

### HasDestinationUrl

`func (o *TargetOptions) HasDestinationUrl() bool`

HasDestinationUrl returns a boolean if a field has been set.

### GetTitle

`func (o *TargetOptions) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *TargetOptions) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *TargetOptions) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *TargetOptions) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### GetCoverImageUrl

`func (o *TargetOptions) GetCoverImageUrl() string`

GetCoverImageUrl returns the CoverImageUrl field if non-nil, zero value otherwise.

### GetCoverImageUrlOk

`func (o *TargetOptions) GetCoverImageUrlOk() (*string, bool)`

GetCoverImageUrlOk returns a tuple with the CoverImageUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCoverImageUrl

`func (o *TargetOptions) SetCoverImageUrl(v string)`

SetCoverImageUrl sets CoverImageUrl field to given value.

### HasCoverImageUrl

`func (o *TargetOptions) HasCoverImageUrl() bool`

HasCoverImageUrl returns a boolean if a field has been set.

### GetReplyToId

`func (o *TargetOptions) GetReplyToId() string`

GetReplyToId returns the ReplyToId field if non-nil, zero value otherwise.

### GetReplyToIdOk

`func (o *TargetOptions) GetReplyToIdOk() (*string, bool)`

GetReplyToIdOk returns a tuple with the ReplyToId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplyToId

`func (o *TargetOptions) SetReplyToId(v string)`

SetReplyToId sets ReplyToId field to given value.

### HasReplyToId

`func (o *TargetOptions) HasReplyToId() bool`

HasReplyToId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


