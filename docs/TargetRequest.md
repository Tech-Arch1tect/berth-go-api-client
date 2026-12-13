# TargetRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ContinueOnFailure** | **bool** |  | 
**ServerId** | **int32** |  | 
**StackName** | **string** |  | 
**Steps** | [**[]StepRequest**](StepRequest.md) |  | 

## Methods

### NewTargetRequest

`func NewTargetRequest(continueOnFailure bool, serverId int32, stackName string, steps []StepRequest, ) *TargetRequest`

NewTargetRequest instantiates a new TargetRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTargetRequestWithDefaults

`func NewTargetRequestWithDefaults() *TargetRequest`

NewTargetRequestWithDefaults instantiates a new TargetRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContinueOnFailure

`func (o *TargetRequest) GetContinueOnFailure() bool`

GetContinueOnFailure returns the ContinueOnFailure field if non-nil, zero value otherwise.

### GetContinueOnFailureOk

`func (o *TargetRequest) GetContinueOnFailureOk() (*bool, bool)`

GetContinueOnFailureOk returns a tuple with the ContinueOnFailure field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContinueOnFailure

`func (o *TargetRequest) SetContinueOnFailure(v bool)`

SetContinueOnFailure sets ContinueOnFailure field to given value.


### GetServerId

`func (o *TargetRequest) GetServerId() int32`

GetServerId returns the ServerId field if non-nil, zero value otherwise.

### GetServerIdOk

`func (o *TargetRequest) GetServerIdOk() (*int32, bool)`

GetServerIdOk returns a tuple with the ServerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerId

`func (o *TargetRequest) SetServerId(v int32)`

SetServerId sets ServerId field to given value.


### GetStackName

`func (o *TargetRequest) GetStackName() string`

GetStackName returns the StackName field if non-nil, zero value otherwise.

### GetStackNameOk

`func (o *TargetRequest) GetStackNameOk() (*string, bool)`

GetStackNameOk returns a tuple with the StackName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStackName

`func (o *TargetRequest) SetStackName(v string)`

SetStackName sets StackName field to given value.


### GetSteps

`func (o *TargetRequest) GetSteps() []StepRequest`

GetSteps returns the Steps field if non-nil, zero value otherwise.

### GetStepsOk

`func (o *TargetRequest) GetStepsOk() (*[]StepRequest, bool)`

GetStepsOk returns a tuple with the Steps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSteps

`func (o *TargetRequest) SetSteps(v []StepRequest)`

SetSteps sets Steps field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


