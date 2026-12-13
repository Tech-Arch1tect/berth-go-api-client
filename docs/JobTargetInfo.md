# JobTargetInfo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ContinueOnFailure** | **bool** |  | 
**ServerDeleted** | **bool** |  | 
**ServerId** | **int32** |  | 
**ServerName** | **string** |  | 
**StackName** | **string** |  | 
**Steps** | [**[]JobStepInfo**](JobStepInfo.md) |  | 

## Methods

### NewJobTargetInfo

`func NewJobTargetInfo(continueOnFailure bool, serverDeleted bool, serverId int32, serverName string, stackName string, steps []JobStepInfo, ) *JobTargetInfo`

NewJobTargetInfo instantiates a new JobTargetInfo object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewJobTargetInfoWithDefaults

`func NewJobTargetInfoWithDefaults() *JobTargetInfo`

NewJobTargetInfoWithDefaults instantiates a new JobTargetInfo object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContinueOnFailure

`func (o *JobTargetInfo) GetContinueOnFailure() bool`

GetContinueOnFailure returns the ContinueOnFailure field if non-nil, zero value otherwise.

### GetContinueOnFailureOk

`func (o *JobTargetInfo) GetContinueOnFailureOk() (*bool, bool)`

GetContinueOnFailureOk returns a tuple with the ContinueOnFailure field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContinueOnFailure

`func (o *JobTargetInfo) SetContinueOnFailure(v bool)`

SetContinueOnFailure sets ContinueOnFailure field to given value.


### GetServerDeleted

`func (o *JobTargetInfo) GetServerDeleted() bool`

GetServerDeleted returns the ServerDeleted field if non-nil, zero value otherwise.

### GetServerDeletedOk

`func (o *JobTargetInfo) GetServerDeletedOk() (*bool, bool)`

GetServerDeletedOk returns a tuple with the ServerDeleted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerDeleted

`func (o *JobTargetInfo) SetServerDeleted(v bool)`

SetServerDeleted sets ServerDeleted field to given value.


### GetServerId

`func (o *JobTargetInfo) GetServerId() int32`

GetServerId returns the ServerId field if non-nil, zero value otherwise.

### GetServerIdOk

`func (o *JobTargetInfo) GetServerIdOk() (*int32, bool)`

GetServerIdOk returns a tuple with the ServerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerId

`func (o *JobTargetInfo) SetServerId(v int32)`

SetServerId sets ServerId field to given value.


### GetServerName

`func (o *JobTargetInfo) GetServerName() string`

GetServerName returns the ServerName field if non-nil, zero value otherwise.

### GetServerNameOk

`func (o *JobTargetInfo) GetServerNameOk() (*string, bool)`

GetServerNameOk returns a tuple with the ServerName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerName

`func (o *JobTargetInfo) SetServerName(v string)`

SetServerName sets ServerName field to given value.


### GetStackName

`func (o *JobTargetInfo) GetStackName() string`

GetStackName returns the StackName field if non-nil, zero value otherwise.

### GetStackNameOk

`func (o *JobTargetInfo) GetStackNameOk() (*string, bool)`

GetStackNameOk returns a tuple with the StackName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStackName

`func (o *JobTargetInfo) SetStackName(v string)`

SetStackName sets StackName field to given value.


### GetSteps

`func (o *JobTargetInfo) GetSteps() []JobStepInfo`

GetSteps returns the Steps field if non-nil, zero value otherwise.

### GetStepsOk

`func (o *JobTargetInfo) GetStepsOk() (*[]JobStepInfo, bool)`

GetStepsOk returns a tuple with the Steps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSteps

`func (o *JobTargetInfo) SetSteps(v []JobStepInfo)`

SetSteps sets Steps field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


