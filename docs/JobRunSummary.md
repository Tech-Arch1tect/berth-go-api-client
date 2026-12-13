# JobRunSummary

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FinishedAt** | **NullableTime** |  | 
**Id** | **int32** |  | 
**Outcome** | **string** |  | 
**Reason** | **string** |  | 
**ScheduledFor** | **time.Time** |  | 
**StartedAt** | **time.Time** |  | 
**TriggeredBy** | [**NullableUserRef**](UserRef.md) |  | 

## Methods

### NewJobRunSummary

`func NewJobRunSummary(finishedAt NullableTime, id int32, outcome string, reason string, scheduledFor time.Time, startedAt time.Time, triggeredBy NullableUserRef, ) *JobRunSummary`

NewJobRunSummary instantiates a new JobRunSummary object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewJobRunSummaryWithDefaults

`func NewJobRunSummaryWithDefaults() *JobRunSummary`

NewJobRunSummaryWithDefaults instantiates a new JobRunSummary object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFinishedAt

`func (o *JobRunSummary) GetFinishedAt() time.Time`

GetFinishedAt returns the FinishedAt field if non-nil, zero value otherwise.

### GetFinishedAtOk

`func (o *JobRunSummary) GetFinishedAtOk() (*time.Time, bool)`

GetFinishedAtOk returns a tuple with the FinishedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFinishedAt

`func (o *JobRunSummary) SetFinishedAt(v time.Time)`

SetFinishedAt sets FinishedAt field to given value.


### SetFinishedAtNil

`func (o *JobRunSummary) SetFinishedAtNil(b bool)`

 SetFinishedAtNil sets the value for FinishedAt to be an explicit nil

### UnsetFinishedAt
`func (o *JobRunSummary) UnsetFinishedAt()`

UnsetFinishedAt ensures that no value is present for FinishedAt, not even an explicit nil
### GetId

`func (o *JobRunSummary) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *JobRunSummary) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *JobRunSummary) SetId(v int32)`

SetId sets Id field to given value.


### GetOutcome

`func (o *JobRunSummary) GetOutcome() string`

GetOutcome returns the Outcome field if non-nil, zero value otherwise.

### GetOutcomeOk

`func (o *JobRunSummary) GetOutcomeOk() (*string, bool)`

GetOutcomeOk returns a tuple with the Outcome field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutcome

`func (o *JobRunSummary) SetOutcome(v string)`

SetOutcome sets Outcome field to given value.


### GetReason

`func (o *JobRunSummary) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *JobRunSummary) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *JobRunSummary) SetReason(v string)`

SetReason sets Reason field to given value.


### GetScheduledFor

`func (o *JobRunSummary) GetScheduledFor() time.Time`

GetScheduledFor returns the ScheduledFor field if non-nil, zero value otherwise.

### GetScheduledForOk

`func (o *JobRunSummary) GetScheduledForOk() (*time.Time, bool)`

GetScheduledForOk returns a tuple with the ScheduledFor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScheduledFor

`func (o *JobRunSummary) SetScheduledFor(v time.Time)`

SetScheduledFor sets ScheduledFor field to given value.


### GetStartedAt

`func (o *JobRunSummary) GetStartedAt() time.Time`

GetStartedAt returns the StartedAt field if non-nil, zero value otherwise.

### GetStartedAtOk

`func (o *JobRunSummary) GetStartedAtOk() (*time.Time, bool)`

GetStartedAtOk returns a tuple with the StartedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAt

`func (o *JobRunSummary) SetStartedAt(v time.Time)`

SetStartedAt sets StartedAt field to given value.


### GetTriggeredBy

`func (o *JobRunSummary) GetTriggeredBy() UserRef`

GetTriggeredBy returns the TriggeredBy field if non-nil, zero value otherwise.

### GetTriggeredByOk

`func (o *JobRunSummary) GetTriggeredByOk() (*UserRef, bool)`

GetTriggeredByOk returns a tuple with the TriggeredBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTriggeredBy

`func (o *JobRunSummary) SetTriggeredBy(v UserRef)`

SetTriggeredBy sets TriggeredBy field to given value.


### SetTriggeredByNil

`func (o *JobRunSummary) SetTriggeredByNil(b bool)`

 SetTriggeredByNil sets the value for TriggeredBy to be an explicit nil

### UnsetTriggeredBy
`func (o *JobRunSummary) UnsetTriggeredBy()`

UnsetTriggeredBy ensures that no value is present for TriggeredBy, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


