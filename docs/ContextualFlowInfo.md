# ContextualFlowInfo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Title** | Pointer to **string** |  | [optional] 
**Background** | Pointer to **string** |  | [optional] 
**BackgroundThemedUrls** | Pointer to [**NullableThemedUrls**](ThemedUrls.md) |  | [optional] 
**CancelUrl** | **string** |  | 
**Layout** | [**ContextualFlowInfoLayoutEnum**](ContextualFlowInfoLayoutEnum.md) |  | 
**Messages** | Pointer to [**[]FlowMessage**](FlowMessage.md) |  | [optional] 
**ContinuousLoginHold** | Pointer to **bool** |  | [optional] 

## Methods

### NewContextualFlowInfo

`func NewContextualFlowInfo(cancelUrl string, layout ContextualFlowInfoLayoutEnum, ) *ContextualFlowInfo`

NewContextualFlowInfo instantiates a new ContextualFlowInfo object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewContextualFlowInfoWithDefaults

`func NewContextualFlowInfoWithDefaults() *ContextualFlowInfo`

NewContextualFlowInfoWithDefaults instantiates a new ContextualFlowInfo object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTitle

`func (o *ContextualFlowInfo) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *ContextualFlowInfo) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *ContextualFlowInfo) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *ContextualFlowInfo) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### GetBackground

`func (o *ContextualFlowInfo) GetBackground() string`

GetBackground returns the Background field if non-nil, zero value otherwise.

### GetBackgroundOk

`func (o *ContextualFlowInfo) GetBackgroundOk() (*string, bool)`

GetBackgroundOk returns a tuple with the Background field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackground

`func (o *ContextualFlowInfo) SetBackground(v string)`

SetBackground sets Background field to given value.

### HasBackground

`func (o *ContextualFlowInfo) HasBackground() bool`

HasBackground returns a boolean if a field has been set.

### GetBackgroundThemedUrls

`func (o *ContextualFlowInfo) GetBackgroundThemedUrls() ThemedUrls`

GetBackgroundThemedUrls returns the BackgroundThemedUrls field if non-nil, zero value otherwise.

### GetBackgroundThemedUrlsOk

`func (o *ContextualFlowInfo) GetBackgroundThemedUrlsOk() (*ThemedUrls, bool)`

GetBackgroundThemedUrlsOk returns a tuple with the BackgroundThemedUrls field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackgroundThemedUrls

`func (o *ContextualFlowInfo) SetBackgroundThemedUrls(v ThemedUrls)`

SetBackgroundThemedUrls sets BackgroundThemedUrls field to given value.

### HasBackgroundThemedUrls

`func (o *ContextualFlowInfo) HasBackgroundThemedUrls() bool`

HasBackgroundThemedUrls returns a boolean if a field has been set.

### SetBackgroundThemedUrlsNil

`func (o *ContextualFlowInfo) SetBackgroundThemedUrlsNil(b bool)`

 SetBackgroundThemedUrlsNil sets the value for BackgroundThemedUrls to be an explicit nil

### UnsetBackgroundThemedUrls
`func (o *ContextualFlowInfo) UnsetBackgroundThemedUrls()`

UnsetBackgroundThemedUrls ensures that no value is present for BackgroundThemedUrls, not even an explicit nil
### GetCancelUrl

`func (o *ContextualFlowInfo) GetCancelUrl() string`

GetCancelUrl returns the CancelUrl field if non-nil, zero value otherwise.

### GetCancelUrlOk

`func (o *ContextualFlowInfo) GetCancelUrlOk() (*string, bool)`

GetCancelUrlOk returns a tuple with the CancelUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCancelUrl

`func (o *ContextualFlowInfo) SetCancelUrl(v string)`

SetCancelUrl sets CancelUrl field to given value.


### GetLayout

`func (o *ContextualFlowInfo) GetLayout() ContextualFlowInfoLayoutEnum`

GetLayout returns the Layout field if non-nil, zero value otherwise.

### GetLayoutOk

`func (o *ContextualFlowInfo) GetLayoutOk() (*ContextualFlowInfoLayoutEnum, bool)`

GetLayoutOk returns a tuple with the Layout field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLayout

`func (o *ContextualFlowInfo) SetLayout(v ContextualFlowInfoLayoutEnum)`

SetLayout sets Layout field to given value.


### GetMessages

`func (o *ContextualFlowInfo) GetMessages() []FlowMessage`

GetMessages returns the Messages field if non-nil, zero value otherwise.

### GetMessagesOk

`func (o *ContextualFlowInfo) GetMessagesOk() (*[]FlowMessage, bool)`

GetMessagesOk returns a tuple with the Messages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessages

`func (o *ContextualFlowInfo) SetMessages(v []FlowMessage)`

SetMessages sets Messages field to given value.

### HasMessages

`func (o *ContextualFlowInfo) HasMessages() bool`

HasMessages returns a boolean if a field has been set.

### GetContinuousLoginHold

`func (o *ContextualFlowInfo) GetContinuousLoginHold() bool`

GetContinuousLoginHold returns the ContinuousLoginHold field if non-nil, zero value otherwise.

### GetContinuousLoginHoldOk

`func (o *ContextualFlowInfo) GetContinuousLoginHoldOk() (*bool, bool)`

GetContinuousLoginHoldOk returns a tuple with the ContinuousLoginHold field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContinuousLoginHold

`func (o *ContextualFlowInfo) SetContinuousLoginHold(v bool)`

SetContinuousLoginHold sets ContinuousLoginHold field to given value.

### HasContinuousLoginHold

`func (o *ContextualFlowInfo) HasContinuousLoginHold() bool`

HasContinuousLoginHold returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


