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
**Privacy** | Pointer to **string** | Privacy level surfaced to TikTok. Audit/sandbox accounts force &#x60;self_only&#x60;: preflight rewrites &#x60;public_to_everyone&#x60; / &#x60;mutual_follow_friend&#x60; to &#x60;self_only&#x60; and emits a &#x60;tiktok_audit_self_only&#x60; warning. Defaults to &#x60;self_only&#x60;. | [optional] 
**DisableComment** | Pointer to **bool** | Disable comments on the video. Defaults to &#x60;false&#x60;. | [optional] 
**DisableDuet** | Pointer to **bool** | Disable Duet on the video. Defaults to &#x60;false&#x60;. | [optional] 
**DisableStitch** | Pointer to **bool** | Disable Stitch on the video. Defaults to &#x60;false&#x60;. | [optional] 
**BrandContentToggle** | Pointer to **bool** | Paid-partnership branded-content disclosure. Mutually exclusive with &#x60;brandOrganicToggle&#x60; (enforced by TikTok at publish); requires the account to have agreed to TikTok&#39;s branded-content rules. Defaults to &#x60;false&#x60;. | [optional] 
**BrandOrganicToggle** | Pointer to **bool** | \&quot;Your own brand\&quot; branded-content disclosure. Requires the account to have agreed to TikTok&#39;s branded-content rules. Defaults to &#x60;false&#x60;. | [optional] 
**ReplyToUri** | Pointer to **string** | AT-URI of the post being replied to. Must be sent together with &#x60;replyToCid&#x60; (a strong ref to the parent). | [optional] 
**ReplyToCid** | Pointer to **string** | CID of the post being replied to. Must be sent together with &#x60;replyToUri&#x60;. | [optional] 
**ReplyRootUri** | Pointer to **string** | AT-URI of the thread root. Must be sent together with &#x60;replyRootCid&#x60; and requires &#x60;replyToUri&#x60; + &#x60;replyToCid&#x60;. Omit to reply to a top-level post — root defaults to the parent. | [optional] 
**ReplyRootCid** | Pointer to **string** | CID of the thread root. Must be sent together with &#x60;replyRootUri&#x60;. | [optional] 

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

### GetPrivacy

`func (o *TargetOptions) GetPrivacy() string`

GetPrivacy returns the Privacy field if non-nil, zero value otherwise.

### GetPrivacyOk

`func (o *TargetOptions) GetPrivacyOk() (*string, bool)`

GetPrivacyOk returns a tuple with the Privacy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrivacy

`func (o *TargetOptions) SetPrivacy(v string)`

SetPrivacy sets Privacy field to given value.

### HasPrivacy

`func (o *TargetOptions) HasPrivacy() bool`

HasPrivacy returns a boolean if a field has been set.

### GetDisableComment

`func (o *TargetOptions) GetDisableComment() bool`

GetDisableComment returns the DisableComment field if non-nil, zero value otherwise.

### GetDisableCommentOk

`func (o *TargetOptions) GetDisableCommentOk() (*bool, bool)`

GetDisableCommentOk returns a tuple with the DisableComment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisableComment

`func (o *TargetOptions) SetDisableComment(v bool)`

SetDisableComment sets DisableComment field to given value.

### HasDisableComment

`func (o *TargetOptions) HasDisableComment() bool`

HasDisableComment returns a boolean if a field has been set.

### GetDisableDuet

`func (o *TargetOptions) GetDisableDuet() bool`

GetDisableDuet returns the DisableDuet field if non-nil, zero value otherwise.

### GetDisableDuetOk

`func (o *TargetOptions) GetDisableDuetOk() (*bool, bool)`

GetDisableDuetOk returns a tuple with the DisableDuet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisableDuet

`func (o *TargetOptions) SetDisableDuet(v bool)`

SetDisableDuet sets DisableDuet field to given value.

### HasDisableDuet

`func (o *TargetOptions) HasDisableDuet() bool`

HasDisableDuet returns a boolean if a field has been set.

### GetDisableStitch

`func (o *TargetOptions) GetDisableStitch() bool`

GetDisableStitch returns the DisableStitch field if non-nil, zero value otherwise.

### GetDisableStitchOk

`func (o *TargetOptions) GetDisableStitchOk() (*bool, bool)`

GetDisableStitchOk returns a tuple with the DisableStitch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisableStitch

`func (o *TargetOptions) SetDisableStitch(v bool)`

SetDisableStitch sets DisableStitch field to given value.

### HasDisableStitch

`func (o *TargetOptions) HasDisableStitch() bool`

HasDisableStitch returns a boolean if a field has been set.

### GetBrandContentToggle

`func (o *TargetOptions) GetBrandContentToggle() bool`

GetBrandContentToggle returns the BrandContentToggle field if non-nil, zero value otherwise.

### GetBrandContentToggleOk

`func (o *TargetOptions) GetBrandContentToggleOk() (*bool, bool)`

GetBrandContentToggleOk returns a tuple with the BrandContentToggle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBrandContentToggle

`func (o *TargetOptions) SetBrandContentToggle(v bool)`

SetBrandContentToggle sets BrandContentToggle field to given value.

### HasBrandContentToggle

`func (o *TargetOptions) HasBrandContentToggle() bool`

HasBrandContentToggle returns a boolean if a field has been set.

### GetBrandOrganicToggle

`func (o *TargetOptions) GetBrandOrganicToggle() bool`

GetBrandOrganicToggle returns the BrandOrganicToggle field if non-nil, zero value otherwise.

### GetBrandOrganicToggleOk

`func (o *TargetOptions) GetBrandOrganicToggleOk() (*bool, bool)`

GetBrandOrganicToggleOk returns a tuple with the BrandOrganicToggle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBrandOrganicToggle

`func (o *TargetOptions) SetBrandOrganicToggle(v bool)`

SetBrandOrganicToggle sets BrandOrganicToggle field to given value.

### HasBrandOrganicToggle

`func (o *TargetOptions) HasBrandOrganicToggle() bool`

HasBrandOrganicToggle returns a boolean if a field has been set.

### GetReplyToUri

`func (o *TargetOptions) GetReplyToUri() string`

GetReplyToUri returns the ReplyToUri field if non-nil, zero value otherwise.

### GetReplyToUriOk

`func (o *TargetOptions) GetReplyToUriOk() (*string, bool)`

GetReplyToUriOk returns a tuple with the ReplyToUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplyToUri

`func (o *TargetOptions) SetReplyToUri(v string)`

SetReplyToUri sets ReplyToUri field to given value.

### HasReplyToUri

`func (o *TargetOptions) HasReplyToUri() bool`

HasReplyToUri returns a boolean if a field has been set.

### GetReplyToCid

`func (o *TargetOptions) GetReplyToCid() string`

GetReplyToCid returns the ReplyToCid field if non-nil, zero value otherwise.

### GetReplyToCidOk

`func (o *TargetOptions) GetReplyToCidOk() (*string, bool)`

GetReplyToCidOk returns a tuple with the ReplyToCid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplyToCid

`func (o *TargetOptions) SetReplyToCid(v string)`

SetReplyToCid sets ReplyToCid field to given value.

### HasReplyToCid

`func (o *TargetOptions) HasReplyToCid() bool`

HasReplyToCid returns a boolean if a field has been set.

### GetReplyRootUri

`func (o *TargetOptions) GetReplyRootUri() string`

GetReplyRootUri returns the ReplyRootUri field if non-nil, zero value otherwise.

### GetReplyRootUriOk

`func (o *TargetOptions) GetReplyRootUriOk() (*string, bool)`

GetReplyRootUriOk returns a tuple with the ReplyRootUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplyRootUri

`func (o *TargetOptions) SetReplyRootUri(v string)`

SetReplyRootUri sets ReplyRootUri field to given value.

### HasReplyRootUri

`func (o *TargetOptions) HasReplyRootUri() bool`

HasReplyRootUri returns a boolean if a field has been set.

### GetReplyRootCid

`func (o *TargetOptions) GetReplyRootCid() string`

GetReplyRootCid returns the ReplyRootCid field if non-nil, zero value otherwise.

### GetReplyRootCidOk

`func (o *TargetOptions) GetReplyRootCidOk() (*string, bool)`

GetReplyRootCidOk returns a tuple with the ReplyRootCid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplyRootCid

`func (o *TargetOptions) SetReplyRootCid(v string)`

SetReplyRootCid sets ReplyRootCid field to given value.

### HasReplyRootCid

`func (o *TargetOptions) HasReplyRootCid() bool`

HasReplyRootCid returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


