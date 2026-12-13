# JobInfo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CanEdit** | **bool** |  | 
**CanOperate** | **bool** |  | 
**CreatedAt** | **time.Time** |  | 
**CronExpression** | **string** |  | 
**Destinations** | [**[]DestinationOption**](DestinationOption.md) |  | 
**Id** | **int32** |  | 
**LastRun** | [**NullableJobRunSummary**](JobRunSummary.md) |  | 
**Name** | **string** |  | 
**NextRuns** | [**[]time.Time**](time.Time.md) |  | 
**NotifyOn** | **string** |  | 
**Owner** | [**UserRef**](UserRef.md) |  | 
**PausedAt** | **NullableTime** |  | 
**PausedBy** | [**NullableUserRef**](UserRef.md) |  | 
**PausedReason** | **string** |  | 
**Servers** | [**[]JobServerInfo**](JobServerInfo.md) |  | 
**StackName** | **string** |  | 
**Steps** | [**[]JobStepInfo**](JobStepInfo.md) |  | 
**Timezone** | **string** |  | 
**UpdatedAt** | **time.Time** |  | 
**WindowEnd** | **string** |  | 

## Methods

### NewJobInfo

`func NewJobInfo(canEdit bool, canOperate bool, createdAt time.Time, cronExpression string, destinations []DestinationOption, id int32, lastRun NullableJobRunSummary, name string, nextRuns []time.Time, notifyOn string, owner UserRef, pausedAt NullableTime, pausedBy NullableUserRef, pausedReason string, servers []JobServerInfo, stackName string, steps []JobStepInfo, timezone string, updatedAt time.Time, windowEnd string, ) *JobInfo`

NewJobInfo instantiates a new JobInfo object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewJobInfoWithDefaults

`func NewJobInfoWithDefaults() *JobInfo`

NewJobInfoWithDefaults instantiates a new JobInfo object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCanEdit

`func (o *JobInfo) GetCanEdit() bool`

GetCanEdit returns the CanEdit field if non-nil, zero value otherwise.

### GetCanEditOk

`func (o *JobInfo) GetCanEditOk() (*bool, bool)`

GetCanEditOk returns a tuple with the CanEdit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCanEdit

`func (o *JobInfo) SetCanEdit(v bool)`

SetCanEdit sets CanEdit field to given value.


### GetCanOperate

`func (o *JobInfo) GetCanOperate() bool`

GetCanOperate returns the CanOperate field if non-nil, zero value otherwise.

### GetCanOperateOk

`func (o *JobInfo) GetCanOperateOk() (*bool, bool)`

GetCanOperateOk returns a tuple with the CanOperate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCanOperate

`func (o *JobInfo) SetCanOperate(v bool)`

SetCanOperate sets CanOperate field to given value.


### GetCreatedAt

`func (o *JobInfo) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *JobInfo) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *JobInfo) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetCronExpression

`func (o *JobInfo) GetCronExpression() string`

GetCronExpression returns the CronExpression field if non-nil, zero value otherwise.

### GetCronExpressionOk

`func (o *JobInfo) GetCronExpressionOk() (*string, bool)`

GetCronExpressionOk returns a tuple with the CronExpression field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCronExpression

`func (o *JobInfo) SetCronExpression(v string)`

SetCronExpression sets CronExpression field to given value.


### GetDestinations

`func (o *JobInfo) GetDestinations() []DestinationOption`

GetDestinations returns the Destinations field if non-nil, zero value otherwise.

### GetDestinationsOk

`func (o *JobInfo) GetDestinationsOk() (*[]DestinationOption, bool)`

GetDestinationsOk returns a tuple with the Destinations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinations

`func (o *JobInfo) SetDestinations(v []DestinationOption)`

SetDestinations sets Destinations field to given value.


### GetId

`func (o *JobInfo) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *JobInfo) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *JobInfo) SetId(v int32)`

SetId sets Id field to given value.


### GetLastRun

`func (o *JobInfo) GetLastRun() JobRunSummary`

GetLastRun returns the LastRun field if non-nil, zero value otherwise.

### GetLastRunOk

`func (o *JobInfo) GetLastRunOk() (*JobRunSummary, bool)`

GetLastRunOk returns a tuple with the LastRun field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastRun

`func (o *JobInfo) SetLastRun(v JobRunSummary)`

SetLastRun sets LastRun field to given value.


### SetLastRunNil

`func (o *JobInfo) SetLastRunNil(b bool)`

 SetLastRunNil sets the value for LastRun to be an explicit nil

### UnsetLastRun
`func (o *JobInfo) UnsetLastRun()`

UnsetLastRun ensures that no value is present for LastRun, not even an explicit nil
### GetName

`func (o *JobInfo) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *JobInfo) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *JobInfo) SetName(v string)`

SetName sets Name field to given value.


### GetNextRuns

`func (o *JobInfo) GetNextRuns() []time.Time`

GetNextRuns returns the NextRuns field if non-nil, zero value otherwise.

### GetNextRunsOk

`func (o *JobInfo) GetNextRunsOk() (*[]time.Time, bool)`

GetNextRunsOk returns a tuple with the NextRuns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextRuns

`func (o *JobInfo) SetNextRuns(v []time.Time)`

SetNextRuns sets NextRuns field to given value.


### GetNotifyOn

`func (o *JobInfo) GetNotifyOn() string`

GetNotifyOn returns the NotifyOn field if non-nil, zero value otherwise.

### GetNotifyOnOk

`func (o *JobInfo) GetNotifyOnOk() (*string, bool)`

GetNotifyOnOk returns a tuple with the NotifyOn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotifyOn

`func (o *JobInfo) SetNotifyOn(v string)`

SetNotifyOn sets NotifyOn field to given value.


### GetOwner

`func (o *JobInfo) GetOwner() UserRef`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *JobInfo) GetOwnerOk() (*UserRef, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *JobInfo) SetOwner(v UserRef)`

SetOwner sets Owner field to given value.


### GetPausedAt

`func (o *JobInfo) GetPausedAt() time.Time`

GetPausedAt returns the PausedAt field if non-nil, zero value otherwise.

### GetPausedAtOk

`func (o *JobInfo) GetPausedAtOk() (*time.Time, bool)`

GetPausedAtOk returns a tuple with the PausedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPausedAt

`func (o *JobInfo) SetPausedAt(v time.Time)`

SetPausedAt sets PausedAt field to given value.


### SetPausedAtNil

`func (o *JobInfo) SetPausedAtNil(b bool)`

 SetPausedAtNil sets the value for PausedAt to be an explicit nil

### UnsetPausedAt
`func (o *JobInfo) UnsetPausedAt()`

UnsetPausedAt ensures that no value is present for PausedAt, not even an explicit nil
### GetPausedBy

`func (o *JobInfo) GetPausedBy() UserRef`

GetPausedBy returns the PausedBy field if non-nil, zero value otherwise.

### GetPausedByOk

`func (o *JobInfo) GetPausedByOk() (*UserRef, bool)`

GetPausedByOk returns a tuple with the PausedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPausedBy

`func (o *JobInfo) SetPausedBy(v UserRef)`

SetPausedBy sets PausedBy field to given value.


### SetPausedByNil

`func (o *JobInfo) SetPausedByNil(b bool)`

 SetPausedByNil sets the value for PausedBy to be an explicit nil

### UnsetPausedBy
`func (o *JobInfo) UnsetPausedBy()`

UnsetPausedBy ensures that no value is present for PausedBy, not even an explicit nil
### GetPausedReason

`func (o *JobInfo) GetPausedReason() string`

GetPausedReason returns the PausedReason field if non-nil, zero value otherwise.

### GetPausedReasonOk

`func (o *JobInfo) GetPausedReasonOk() (*string, bool)`

GetPausedReasonOk returns a tuple with the PausedReason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPausedReason

`func (o *JobInfo) SetPausedReason(v string)`

SetPausedReason sets PausedReason field to given value.


### GetServers

`func (o *JobInfo) GetServers() []JobServerInfo`

GetServers returns the Servers field if non-nil, zero value otherwise.

### GetServersOk

`func (o *JobInfo) GetServersOk() (*[]JobServerInfo, bool)`

GetServersOk returns a tuple with the Servers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServers

`func (o *JobInfo) SetServers(v []JobServerInfo)`

SetServers sets Servers field to given value.


### GetStackName

`func (o *JobInfo) GetStackName() string`

GetStackName returns the StackName field if non-nil, zero value otherwise.

### GetStackNameOk

`func (o *JobInfo) GetStackNameOk() (*string, bool)`

GetStackNameOk returns a tuple with the StackName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStackName

`func (o *JobInfo) SetStackName(v string)`

SetStackName sets StackName field to given value.


### GetSteps

`func (o *JobInfo) GetSteps() []JobStepInfo`

GetSteps returns the Steps field if non-nil, zero value otherwise.

### GetStepsOk

`func (o *JobInfo) GetStepsOk() (*[]JobStepInfo, bool)`

GetStepsOk returns a tuple with the Steps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSteps

`func (o *JobInfo) SetSteps(v []JobStepInfo)`

SetSteps sets Steps field to given value.


### GetTimezone

`func (o *JobInfo) GetTimezone() string`

GetTimezone returns the Timezone field if non-nil, zero value otherwise.

### GetTimezoneOk

`func (o *JobInfo) GetTimezoneOk() (*string, bool)`

GetTimezoneOk returns a tuple with the Timezone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimezone

`func (o *JobInfo) SetTimezone(v string)`

SetTimezone sets Timezone field to given value.


### GetUpdatedAt

`func (o *JobInfo) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *JobInfo) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *JobInfo) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.


### GetWindowEnd

`func (o *JobInfo) GetWindowEnd() string`

GetWindowEnd returns the WindowEnd field if non-nil, zero value otherwise.

### GetWindowEndOk

`func (o *JobInfo) GetWindowEndOk() (*string, bool)`

GetWindowEndOk returns a tuple with the WindowEnd field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWindowEnd

`func (o *JobInfo) SetWindowEnd(v string)`

SetWindowEnd sets WindowEnd field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


