# JobStatus

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**LastRun** | [**NullableJobRunStatus**](JobRunStatus.md) |  | 
**Name** | **string** |  | 
**NextRunAt** | **NullableTime** |  | 
**Paused** | **bool** |  | 
**Servers** | **[]string** |  | 
**Stack** | **string** |  | 

## Methods

### NewJobStatus

`func NewJobStatus(lastRun NullableJobRunStatus, name string, nextRunAt NullableTime, paused bool, servers []string, stack string, ) *JobStatus`

NewJobStatus instantiates a new JobStatus object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewJobStatusWithDefaults

`func NewJobStatusWithDefaults() *JobStatus`

NewJobStatusWithDefaults instantiates a new JobStatus object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLastRun

`func (o *JobStatus) GetLastRun() JobRunStatus`

GetLastRun returns the LastRun field if non-nil, zero value otherwise.

### GetLastRunOk

`func (o *JobStatus) GetLastRunOk() (*JobRunStatus, bool)`

GetLastRunOk returns a tuple with the LastRun field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastRun

`func (o *JobStatus) SetLastRun(v JobRunStatus)`

SetLastRun sets LastRun field to given value.


### SetLastRunNil

`func (o *JobStatus) SetLastRunNil(b bool)`

 SetLastRunNil sets the value for LastRun to be an explicit nil

### UnsetLastRun
`func (o *JobStatus) UnsetLastRun()`

UnsetLastRun ensures that no value is present for LastRun, not even an explicit nil
### GetName

`func (o *JobStatus) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *JobStatus) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *JobStatus) SetName(v string)`

SetName sets Name field to given value.


### GetNextRunAt

`func (o *JobStatus) GetNextRunAt() time.Time`

GetNextRunAt returns the NextRunAt field if non-nil, zero value otherwise.

### GetNextRunAtOk

`func (o *JobStatus) GetNextRunAtOk() (*time.Time, bool)`

GetNextRunAtOk returns a tuple with the NextRunAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextRunAt

`func (o *JobStatus) SetNextRunAt(v time.Time)`

SetNextRunAt sets NextRunAt field to given value.


### SetNextRunAtNil

`func (o *JobStatus) SetNextRunAtNil(b bool)`

 SetNextRunAtNil sets the value for NextRunAt to be an explicit nil

### UnsetNextRunAt
`func (o *JobStatus) UnsetNextRunAt()`

UnsetNextRunAt ensures that no value is present for NextRunAt, not even an explicit nil
### GetPaused

`func (o *JobStatus) GetPaused() bool`

GetPaused returns the Paused field if non-nil, zero value otherwise.

### GetPausedOk

`func (o *JobStatus) GetPausedOk() (*bool, bool)`

GetPausedOk returns a tuple with the Paused field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPaused

`func (o *JobStatus) SetPaused(v bool)`

SetPaused sets Paused field to given value.


### GetServers

`func (o *JobStatus) GetServers() []string`

GetServers returns the Servers field if non-nil, zero value otherwise.

### GetServersOk

`func (o *JobStatus) GetServersOk() (*[]string, bool)`

GetServersOk returns a tuple with the Servers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServers

`func (o *JobStatus) SetServers(v []string)`

SetServers sets Servers field to given value.


### GetStack

`func (o *JobStatus) GetStack() string`

GetStack returns the Stack field if non-nil, zero value otherwise.

### GetStackOk

`func (o *JobStatus) GetStackOk() (*string, bool)`

GetStackOk returns a tuple with the Stack field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStack

`func (o *JobStatus) SetStack(v string)`

SetStack sets Stack field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


