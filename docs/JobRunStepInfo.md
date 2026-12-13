# JobRunStepInfo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Arguments** | **[]string** |  | 
**ExitCode** | **NullableInt32** |  | 
**FinishedAt** | **NullableTime** |  | 
**Id** | **int32** |  | 
**Operation** | **string** |  | 
**OperationLogId** | **NullableInt32** |  | 
**Reason** | **string** |  | 
**RunAfterFailure** | **bool** |  | 
**Services** | **[]string** |  | 
**StartedAt** | **NullableTime** |  | 
**State** | **string** |  | 
**Type** | **string** |  | 

## Methods

### NewJobRunStepInfo

`func NewJobRunStepInfo(arguments []string, exitCode NullableInt32, finishedAt NullableTime, id int32, operation string, operationLogId NullableInt32, reason string, runAfterFailure bool, services []string, startedAt NullableTime, state string, type_ string, ) *JobRunStepInfo`

NewJobRunStepInfo instantiates a new JobRunStepInfo object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewJobRunStepInfoWithDefaults

`func NewJobRunStepInfoWithDefaults() *JobRunStepInfo`

NewJobRunStepInfoWithDefaults instantiates a new JobRunStepInfo object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetArguments

`func (o *JobRunStepInfo) GetArguments() []string`

GetArguments returns the Arguments field if non-nil, zero value otherwise.

### GetArgumentsOk

`func (o *JobRunStepInfo) GetArgumentsOk() (*[]string, bool)`

GetArgumentsOk returns a tuple with the Arguments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArguments

`func (o *JobRunStepInfo) SetArguments(v []string)`

SetArguments sets Arguments field to given value.


### GetExitCode

`func (o *JobRunStepInfo) GetExitCode() int32`

GetExitCode returns the ExitCode field if non-nil, zero value otherwise.

### GetExitCodeOk

`func (o *JobRunStepInfo) GetExitCodeOk() (*int32, bool)`

GetExitCodeOk returns a tuple with the ExitCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExitCode

`func (o *JobRunStepInfo) SetExitCode(v int32)`

SetExitCode sets ExitCode field to given value.


### SetExitCodeNil

`func (o *JobRunStepInfo) SetExitCodeNil(b bool)`

 SetExitCodeNil sets the value for ExitCode to be an explicit nil

### UnsetExitCode
`func (o *JobRunStepInfo) UnsetExitCode()`

UnsetExitCode ensures that no value is present for ExitCode, not even an explicit nil
### GetFinishedAt

`func (o *JobRunStepInfo) GetFinishedAt() time.Time`

GetFinishedAt returns the FinishedAt field if non-nil, zero value otherwise.

### GetFinishedAtOk

`func (o *JobRunStepInfo) GetFinishedAtOk() (*time.Time, bool)`

GetFinishedAtOk returns a tuple with the FinishedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFinishedAt

`func (o *JobRunStepInfo) SetFinishedAt(v time.Time)`

SetFinishedAt sets FinishedAt field to given value.


### SetFinishedAtNil

`func (o *JobRunStepInfo) SetFinishedAtNil(b bool)`

 SetFinishedAtNil sets the value for FinishedAt to be an explicit nil

### UnsetFinishedAt
`func (o *JobRunStepInfo) UnsetFinishedAt()`

UnsetFinishedAt ensures that no value is present for FinishedAt, not even an explicit nil
### GetId

`func (o *JobRunStepInfo) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *JobRunStepInfo) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *JobRunStepInfo) SetId(v int32)`

SetId sets Id field to given value.


### GetOperation

`func (o *JobRunStepInfo) GetOperation() string`

GetOperation returns the Operation field if non-nil, zero value otherwise.

### GetOperationOk

`func (o *JobRunStepInfo) GetOperationOk() (*string, bool)`

GetOperationOk returns a tuple with the Operation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOperation

`func (o *JobRunStepInfo) SetOperation(v string)`

SetOperation sets Operation field to given value.


### GetOperationLogId

`func (o *JobRunStepInfo) GetOperationLogId() int32`

GetOperationLogId returns the OperationLogId field if non-nil, zero value otherwise.

### GetOperationLogIdOk

`func (o *JobRunStepInfo) GetOperationLogIdOk() (*int32, bool)`

GetOperationLogIdOk returns a tuple with the OperationLogId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOperationLogId

`func (o *JobRunStepInfo) SetOperationLogId(v int32)`

SetOperationLogId sets OperationLogId field to given value.


### SetOperationLogIdNil

`func (o *JobRunStepInfo) SetOperationLogIdNil(b bool)`

 SetOperationLogIdNil sets the value for OperationLogId to be an explicit nil

### UnsetOperationLogId
`func (o *JobRunStepInfo) UnsetOperationLogId()`

UnsetOperationLogId ensures that no value is present for OperationLogId, not even an explicit nil
### GetReason

`func (o *JobRunStepInfo) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *JobRunStepInfo) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *JobRunStepInfo) SetReason(v string)`

SetReason sets Reason field to given value.


### GetRunAfterFailure

`func (o *JobRunStepInfo) GetRunAfterFailure() bool`

GetRunAfterFailure returns the RunAfterFailure field if non-nil, zero value otherwise.

### GetRunAfterFailureOk

`func (o *JobRunStepInfo) GetRunAfterFailureOk() (*bool, bool)`

GetRunAfterFailureOk returns a tuple with the RunAfterFailure field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRunAfterFailure

`func (o *JobRunStepInfo) SetRunAfterFailure(v bool)`

SetRunAfterFailure sets RunAfterFailure field to given value.


### GetServices

`func (o *JobRunStepInfo) GetServices() []string`

GetServices returns the Services field if non-nil, zero value otherwise.

### GetServicesOk

`func (o *JobRunStepInfo) GetServicesOk() (*[]string, bool)`

GetServicesOk returns a tuple with the Services field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServices

`func (o *JobRunStepInfo) SetServices(v []string)`

SetServices sets Services field to given value.


### GetStartedAt

`func (o *JobRunStepInfo) GetStartedAt() time.Time`

GetStartedAt returns the StartedAt field if non-nil, zero value otherwise.

### GetStartedAtOk

`func (o *JobRunStepInfo) GetStartedAtOk() (*time.Time, bool)`

GetStartedAtOk returns a tuple with the StartedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAt

`func (o *JobRunStepInfo) SetStartedAt(v time.Time)`

SetStartedAt sets StartedAt field to given value.


### SetStartedAtNil

`func (o *JobRunStepInfo) SetStartedAtNil(b bool)`

 SetStartedAtNil sets the value for StartedAt to be an explicit nil

### UnsetStartedAt
`func (o *JobRunStepInfo) UnsetStartedAt()`

UnsetStartedAt ensures that no value is present for StartedAt, not even an explicit nil
### GetState

`func (o *JobRunStepInfo) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *JobRunStepInfo) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *JobRunStepInfo) SetState(v string)`

SetState sets State field to given value.


### GetType

`func (o *JobRunStepInfo) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *JobRunStepInfo) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *JobRunStepInfo) SetType(v string)`

SetType sets Type field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


