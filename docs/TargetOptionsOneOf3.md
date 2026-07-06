# TargetOptionsOneOf3

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Platform** | **string** |  | 
**Privacy** | Pointer to **string** | Privacy level surfaced to TikTok. Audit/sandbox accounts force &#x60;self_only&#x60;: preflight rewrites &#x60;public_to_everyone&#x60; / &#x60;mutual_follow_friend&#x60; to &#x60;self_only&#x60; and emits a &#x60;tiktok_audit_self_only&#x60; warning. Defaults to &#x60;self_only&#x60;. | [optional] 
**DisableComment** | Pointer to **bool** | Disable comments on the video. Defaults to &#x60;false&#x60;. | [optional] 
**DisableDuet** | Pointer to **bool** | Disable Duet on the video. Defaults to &#x60;false&#x60;. | [optional] 
**DisableStitch** | Pointer to **bool** | Disable Stitch on the video. Defaults to &#x60;false&#x60;. | [optional] 
**BrandContentToggle** | Pointer to **bool** | Paid-partnership branded-content disclosure. Mutually exclusive with &#x60;brandOrganicToggle&#x60; (enforced by TikTok at publish); requires the account to have agreed to TikTok&#39;s branded-content rules. Defaults to &#x60;false&#x60;. | [optional] 
**BrandOrganicToggle** | Pointer to **bool** | \&quot;Your own brand\&quot; branded-content disclosure. Requires the account to have agreed to TikTok&#39;s branded-content rules. Defaults to &#x60;false&#x60;. | [optional] 

## Methods

### NewTargetOptionsOneOf3

`func NewTargetOptionsOneOf3(platform string, ) *TargetOptionsOneOf3`

NewTargetOptionsOneOf3 instantiates a new TargetOptionsOneOf3 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTargetOptionsOneOf3WithDefaults

`func NewTargetOptionsOneOf3WithDefaults() *TargetOptionsOneOf3`

NewTargetOptionsOneOf3WithDefaults instantiates a new TargetOptionsOneOf3 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPlatform

`func (o *TargetOptionsOneOf3) GetPlatform() string`

GetPlatform returns the Platform field if non-nil, zero value otherwise.

### GetPlatformOk

`func (o *TargetOptionsOneOf3) GetPlatformOk() (*string, bool)`

GetPlatformOk returns a tuple with the Platform field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatform

`func (o *TargetOptionsOneOf3) SetPlatform(v string)`

SetPlatform sets Platform field to given value.


### GetPrivacy

`func (o *TargetOptionsOneOf3) GetPrivacy() string`

GetPrivacy returns the Privacy field if non-nil, zero value otherwise.

### GetPrivacyOk

`func (o *TargetOptionsOneOf3) GetPrivacyOk() (*string, bool)`

GetPrivacyOk returns a tuple with the Privacy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrivacy

`func (o *TargetOptionsOneOf3) SetPrivacy(v string)`

SetPrivacy sets Privacy field to given value.

### HasPrivacy

`func (o *TargetOptionsOneOf3) HasPrivacy() bool`

HasPrivacy returns a boolean if a field has been set.

### GetDisableComment

`func (o *TargetOptionsOneOf3) GetDisableComment() bool`

GetDisableComment returns the DisableComment field if non-nil, zero value otherwise.

### GetDisableCommentOk

`func (o *TargetOptionsOneOf3) GetDisableCommentOk() (*bool, bool)`

GetDisableCommentOk returns a tuple with the DisableComment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisableComment

`func (o *TargetOptionsOneOf3) SetDisableComment(v bool)`

SetDisableComment sets DisableComment field to given value.

### HasDisableComment

`func (o *TargetOptionsOneOf3) HasDisableComment() bool`

HasDisableComment returns a boolean if a field has been set.

### GetDisableDuet

`func (o *TargetOptionsOneOf3) GetDisableDuet() bool`

GetDisableDuet returns the DisableDuet field if non-nil, zero value otherwise.

### GetDisableDuetOk

`func (o *TargetOptionsOneOf3) GetDisableDuetOk() (*bool, bool)`

GetDisableDuetOk returns a tuple with the DisableDuet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisableDuet

`func (o *TargetOptionsOneOf3) SetDisableDuet(v bool)`

SetDisableDuet sets DisableDuet field to given value.

### HasDisableDuet

`func (o *TargetOptionsOneOf3) HasDisableDuet() bool`

HasDisableDuet returns a boolean if a field has been set.

### GetDisableStitch

`func (o *TargetOptionsOneOf3) GetDisableStitch() bool`

GetDisableStitch returns the DisableStitch field if non-nil, zero value otherwise.

### GetDisableStitchOk

`func (o *TargetOptionsOneOf3) GetDisableStitchOk() (*bool, bool)`

GetDisableStitchOk returns a tuple with the DisableStitch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisableStitch

`func (o *TargetOptionsOneOf3) SetDisableStitch(v bool)`

SetDisableStitch sets DisableStitch field to given value.

### HasDisableStitch

`func (o *TargetOptionsOneOf3) HasDisableStitch() bool`

HasDisableStitch returns a boolean if a field has been set.

### GetBrandContentToggle

`func (o *TargetOptionsOneOf3) GetBrandContentToggle() bool`

GetBrandContentToggle returns the BrandContentToggle field if non-nil, zero value otherwise.

### GetBrandContentToggleOk

`func (o *TargetOptionsOneOf3) GetBrandContentToggleOk() (*bool, bool)`

GetBrandContentToggleOk returns a tuple with the BrandContentToggle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBrandContentToggle

`func (o *TargetOptionsOneOf3) SetBrandContentToggle(v bool)`

SetBrandContentToggle sets BrandContentToggle field to given value.

### HasBrandContentToggle

`func (o *TargetOptionsOneOf3) HasBrandContentToggle() bool`

HasBrandContentToggle returns a boolean if a field has been set.

### GetBrandOrganicToggle

`func (o *TargetOptionsOneOf3) GetBrandOrganicToggle() bool`

GetBrandOrganicToggle returns the BrandOrganicToggle field if non-nil, zero value otherwise.

### GetBrandOrganicToggleOk

`func (o *TargetOptionsOneOf3) GetBrandOrganicToggleOk() (*bool, bool)`

GetBrandOrganicToggleOk returns a tuple with the BrandOrganicToggle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBrandOrganicToggle

`func (o *TargetOptionsOneOf3) SetBrandOrganicToggle(v bool)`

SetBrandOrganicToggle sets BrandOrganicToggle field to given value.

### HasBrandOrganicToggle

`func (o *TargetOptionsOneOf3) HasBrandOrganicToggle() bool`

HasBrandOrganicToggle returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


