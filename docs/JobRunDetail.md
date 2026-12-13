# JobRunDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FinishedAt** | **NullableTime** |  | 
**Id** | **int32** |  | 
**Notifications** | [**[]RunNotificationInfo**](RunNotificationInfo.md) |  | 
**Outcome** | **string** |  | 
**Reason** | **string** |  | 
**ScheduledFor** | **time.Time** |  | 
**StartedAt** | **time.Time** |  | 
**Targets** | [**[]JobRunTargetInfo**](JobRunTargetInfo.md) |  | 
**TriggeredBy** | [**NullableUserRef**](UserRef.md) |  | 

## Methods

### NewJobRunDetail

`func NewJobRunDetail(finishedAt NullableTime, id int32, notifications []RunNotificationInfo, outcome string, reason string, scheduledFor time.Time, startedAt time.Time, targets []JobRunTargetInfo, triggeredBy NullableUserRef, ) *JobRunDetail`

NewJobRunDetail instantiates a new JobRunDetail object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewJobRunDetailWithDefaults

`func NewJobRunDetailWithDefaults() *JobRunDetail`

NewJobRunDetailWithDefaults instantiates a new JobRunDetail object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFinishedAt

`func (o *JobRunDetail) GetFinishedAt() time.Time`

GetFinishedAt returns the FinishedAt field if non-nil, zero value otherwise.

### GetFinishedAtOk

`func (o *JobRunDetail) GetFinishedAtOk() (*time.Time, bool)`

GetFinishedAtOk returns a tuple with the FinishedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFinishedAt

`func (o *JobRunDetail) SetFinishedAt(v time.Time)`

SetFinishedAt sets FinishedAt field to given value.


### SetFinishedAtNil

`func (o *JobRunDetail) SetFinishedAtNil(b bool)`

 SetFinishedAtNil sets the value for FinishedAt to be an explicit nil

### UnsetFinishedAt
`func (o *JobRunDetail) UnsetFinishedAt()`

UnsetFinishedAt ensures that no value is present for FinishedAt, not even an explicit nil
### GetId

`func (o *JobRunDetail) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *JobRunDetail) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *JobRunDetail) SetId(v int32)`

SetId sets Id field to given value.


### GetNotifications

`func (o *JobRunDetail) GetNotifications() []RunNotificationInfo`

GetNotifications returns the Notifications field if non-nil, zero value otherwise.

### GetNotificationsOk

`func (o *JobRunDetail) GetNotificationsOk() (*[]RunNotificationInfo, bool)`

GetNotificationsOk returns a tuple with the Notifications field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotifications

`func (o *JobRunDetail) SetNotifications(v []RunNotificationInfo)`

SetNotifications sets Notifications field to given value.


### GetOutcome

`func (o *JobRunDetail) GetOutcome() string`

GetOutcome returns the Outcome field if non-nil, zero value otherwise.

### GetOutcomeOk

`func (o *JobRunDetail) GetOutcomeOk() (*string, bool)`

GetOutcomeOk returns a tuple with the Outcome field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutcome

`func (o *JobRunDetail) SetOutcome(v string)`

SetOutcome sets Outcome field to given value.


### GetReason

`func (o *JobRunDetail) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *JobRunDetail) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *JobRunDetail) SetReason(v string)`

SetReason sets Reason field to given value.


### GetScheduledFor

`func (o *JobRunDetail) GetScheduledFor() time.Time`

GetScheduledFor returns the ScheduledFor field if non-nil, zero value otherwise.

### GetScheduledForOk

`func (o *JobRunDetail) GetScheduledForOk() (*time.Time, bool)`

GetScheduledForOk returns a tuple with the ScheduledFor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScheduledFor

`func (o *JobRunDetail) SetScheduledFor(v time.Time)`

SetScheduledFor sets ScheduledFor field to given value.


### GetStartedAt

`func (o *JobRunDetail) GetStartedAt() time.Time`

GetStartedAt returns the StartedAt field if non-nil, zero value otherwise.

### GetStartedAtOk

`func (o *JobRunDetail) GetStartedAtOk() (*time.Time, bool)`

GetStartedAtOk returns a tuple with the StartedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAt

`func (o *JobRunDetail) SetStartedAt(v time.Time)`

SetStartedAt sets StartedAt field to given value.


### GetTargets

`func (o *JobRunDetail) GetTargets() []JobRunTargetInfo`

GetTargets returns the Targets field if non-nil, zero value otherwise.

### GetTargetsOk

`func (o *JobRunDetail) GetTargetsOk() (*[]JobRunTargetInfo, bool)`

GetTargetsOk returns a tuple with the Targets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargets

`func (o *JobRunDetail) SetTargets(v []JobRunTargetInfo)`

SetTargets sets Targets field to given value.


### GetTriggeredBy

`func (o *JobRunDetail) GetTriggeredBy() UserRef`

GetTriggeredBy returns the TriggeredBy field if non-nil, zero value otherwise.

### GetTriggeredByOk

`func (o *JobRunDetail) GetTriggeredByOk() (*UserRef, bool)`

GetTriggeredByOk returns a tuple with the TriggeredBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTriggeredBy

`func (o *JobRunDetail) SetTriggeredBy(v UserRef)`

SetTriggeredBy sets TriggeredBy field to given value.


### SetTriggeredByNil

`func (o *JobRunDetail) SetTriggeredByNil(b bool)`

 SetTriggeredByNil sets the value for TriggeredBy to be an explicit nil

### UnsetTriggeredBy
`func (o *JobRunDetail) UnsetTriggeredBy()`

UnsetTriggeredBy ensures that no value is present for TriggeredBy, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


