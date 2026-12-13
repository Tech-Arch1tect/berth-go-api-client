# JobRunTargetInfo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Position** | **int32** |  | 
**Reason** | **string** |  | 
**ServerId** | **int32** |  | 
**ServerName** | **string** |  | 
**StackName** | **string** |  | 
**State** | **string** |  | 
**Steps** | [**[]JobRunStepInfo**](JobRunStepInfo.md) |  | 

## Methods

### NewJobRunTargetInfo

`func NewJobRunTargetInfo(position int32, reason string, serverId int32, serverName string, stackName string, state string, steps []JobRunStepInfo, ) *JobRunTargetInfo`

NewJobRunTargetInfo instantiates a new JobRunTargetInfo object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewJobRunTargetInfoWithDefaults

`func NewJobRunTargetInfoWithDefaults() *JobRunTargetInfo`

NewJobRunTargetInfoWithDefaults instantiates a new JobRunTargetInfo object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPosition

`func (o *JobRunTargetInfo) GetPosition() int32`

GetPosition returns the Position field if non-nil, zero value otherwise.

### GetPositionOk

`func (o *JobRunTargetInfo) GetPositionOk() (*int32, bool)`

GetPositionOk returns a tuple with the Position field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosition

`func (o *JobRunTargetInfo) SetPosition(v int32)`

SetPosition sets Position field to given value.


### GetReason

`func (o *JobRunTargetInfo) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *JobRunTargetInfo) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *JobRunTargetInfo) SetReason(v string)`

SetReason sets Reason field to given value.


### GetServerId

`func (o *JobRunTargetInfo) GetServerId() int32`

GetServerId returns the ServerId field if non-nil, zero value otherwise.

### GetServerIdOk

`func (o *JobRunTargetInfo) GetServerIdOk() (*int32, bool)`

GetServerIdOk returns a tuple with the ServerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerId

`func (o *JobRunTargetInfo) SetServerId(v int32)`

SetServerId sets ServerId field to given value.


### GetServerName

`func (o *JobRunTargetInfo) GetServerName() string`

GetServerName returns the ServerName field if non-nil, zero value otherwise.

### GetServerNameOk

`func (o *JobRunTargetInfo) GetServerNameOk() (*string, bool)`

GetServerNameOk returns a tuple with the ServerName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerName

`func (o *JobRunTargetInfo) SetServerName(v string)`

SetServerName sets ServerName field to given value.


### GetStackName

`func (o *JobRunTargetInfo) GetStackName() string`

GetStackName returns the StackName field if non-nil, zero value otherwise.

### GetStackNameOk

`func (o *JobRunTargetInfo) GetStackNameOk() (*string, bool)`

GetStackNameOk returns a tuple with the StackName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStackName

`func (o *JobRunTargetInfo) SetStackName(v string)`

SetStackName sets StackName field to given value.


### GetState

`func (o *JobRunTargetInfo) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *JobRunTargetInfo) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *JobRunTargetInfo) SetState(v string)`

SetState sets State field to given value.


### GetSteps

`func (o *JobRunTargetInfo) GetSteps() []JobRunStepInfo`

GetSteps returns the Steps field if non-nil, zero value otherwise.

### GetStepsOk

`func (o *JobRunTargetInfo) GetStepsOk() (*[]JobRunStepInfo, bool)`

GetStepsOk returns a tuple with the Steps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSteps

`func (o *JobRunTargetInfo) SetSteps(v []JobRunStepInfo)`

SetSteps sets Steps field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


