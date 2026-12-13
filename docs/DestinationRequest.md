# DestinationRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EmailAddresses** | **[]string** |  | 
**Kind** | **string** |  | 
**Name** | **string** |  | 
**WebhookUrl** | **string** |  | 

## Methods

### NewDestinationRequest

`func NewDestinationRequest(emailAddresses []string, kind string, name string, webhookUrl string, ) *DestinationRequest`

NewDestinationRequest instantiates a new DestinationRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDestinationRequestWithDefaults

`func NewDestinationRequestWithDefaults() *DestinationRequest`

NewDestinationRequestWithDefaults instantiates a new DestinationRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEmailAddresses

`func (o *DestinationRequest) GetEmailAddresses() []string`

GetEmailAddresses returns the EmailAddresses field if non-nil, zero value otherwise.

### GetEmailAddressesOk

`func (o *DestinationRequest) GetEmailAddressesOk() (*[]string, bool)`

GetEmailAddressesOk returns a tuple with the EmailAddresses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmailAddresses

`func (o *DestinationRequest) SetEmailAddresses(v []string)`

SetEmailAddresses sets EmailAddresses field to given value.


### GetKind

`func (o *DestinationRequest) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *DestinationRequest) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *DestinationRequest) SetKind(v string)`

SetKind sets Kind field to given value.


### GetName

`func (o *DestinationRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *DestinationRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *DestinationRequest) SetName(v string)`

SetName sets Name field to given value.


### GetWebhookUrl

`func (o *DestinationRequest) GetWebhookUrl() string`

GetWebhookUrl returns the WebhookUrl field if non-nil, zero value otherwise.

### GetWebhookUrlOk

`func (o *DestinationRequest) GetWebhookUrlOk() (*string, bool)`

GetWebhookUrlOk returns a tuple with the WebhookUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookUrl

`func (o *DestinationRequest) SetWebhookUrl(v string)`

SetWebhookUrl sets WebhookUrl field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


