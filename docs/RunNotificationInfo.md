# RunNotificationInfo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DestinationName** | **string** |  | 
**Reason** | **string** |  | 
**SentAt** | **time.Time** |  | 
**State** | **string** |  | 

## Methods

### NewRunNotificationInfo

`func NewRunNotificationInfo(destinationName string, reason string, sentAt time.Time, state string, ) *RunNotificationInfo`

NewRunNotificationInfo instantiates a new RunNotificationInfo object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRunNotificationInfoWithDefaults

`func NewRunNotificationInfoWithDefaults() *RunNotificationInfo`

NewRunNotificationInfoWithDefaults instantiates a new RunNotificationInfo object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDestinationName

`func (o *RunNotificationInfo) GetDestinationName() string`

GetDestinationName returns the DestinationName field if non-nil, zero value otherwise.

### GetDestinationNameOk

`func (o *RunNotificationInfo) GetDestinationNameOk() (*string, bool)`

GetDestinationNameOk returns a tuple with the DestinationName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationName

`func (o *RunNotificationInfo) SetDestinationName(v string)`

SetDestinationName sets DestinationName field to given value.


### GetReason

`func (o *RunNotificationInfo) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *RunNotificationInfo) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *RunNotificationInfo) SetReason(v string)`

SetReason sets Reason field to given value.


### GetSentAt

`func (o *RunNotificationInfo) GetSentAt() time.Time`

GetSentAt returns the SentAt field if non-nil, zero value otherwise.

### GetSentAtOk

`func (o *RunNotificationInfo) GetSentAtOk() (*time.Time, bool)`

GetSentAtOk returns a tuple with the SentAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSentAt

`func (o *RunNotificationInfo) SetSentAt(v time.Time)`

SetSentAt sets SentAt field to given value.


### GetState

`func (o *RunNotificationInfo) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *RunNotificationInfo) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *RunNotificationInfo) SetState(v string)`

SetState sets State field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


