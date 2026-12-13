# JobStepInfo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Arguments** | **[]string** |  | 
**RunAfterFailure** | **bool** |  | 
**ServerIds** | **[]int32** |  | 
**Service** | **string** |  | 
**SettleSeconds** | **int32** |  | 
**TimeoutSeconds** | **int32** |  | 
**Type** | **string** |  | 

## Methods

### NewJobStepInfo

`func NewJobStepInfo(arguments []string, runAfterFailure bool, serverIds []int32, service string, settleSeconds int32, timeoutSeconds int32, type_ string, ) *JobStepInfo`

NewJobStepInfo instantiates a new JobStepInfo object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewJobStepInfoWithDefaults

`func NewJobStepInfoWithDefaults() *JobStepInfo`

NewJobStepInfoWithDefaults instantiates a new JobStepInfo object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetArguments

`func (o *JobStepInfo) GetArguments() []string`

GetArguments returns the Arguments field if non-nil, zero value otherwise.

### GetArgumentsOk

`func (o *JobStepInfo) GetArgumentsOk() (*[]string, bool)`

GetArgumentsOk returns a tuple with the Arguments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArguments

`func (o *JobStepInfo) SetArguments(v []string)`

SetArguments sets Arguments field to given value.


### GetRunAfterFailure

`func (o *JobStepInfo) GetRunAfterFailure() bool`

GetRunAfterFailure returns the RunAfterFailure field if non-nil, zero value otherwise.

### GetRunAfterFailureOk

`func (o *JobStepInfo) GetRunAfterFailureOk() (*bool, bool)`

GetRunAfterFailureOk returns a tuple with the RunAfterFailure field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRunAfterFailure

`func (o *JobStepInfo) SetRunAfterFailure(v bool)`

SetRunAfterFailure sets RunAfterFailure field to given value.


### GetServerIds

`func (o *JobStepInfo) GetServerIds() []int32`

GetServerIds returns the ServerIds field if non-nil, zero value otherwise.

### GetServerIdsOk

`func (o *JobStepInfo) GetServerIdsOk() (*[]int32, bool)`

GetServerIdsOk returns a tuple with the ServerIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerIds

`func (o *JobStepInfo) SetServerIds(v []int32)`

SetServerIds sets ServerIds field to given value.


### GetService

`func (o *JobStepInfo) GetService() string`

GetService returns the Service field if non-nil, zero value otherwise.

### GetServiceOk

`func (o *JobStepInfo) GetServiceOk() (*string, bool)`

GetServiceOk returns a tuple with the Service field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetService

`func (o *JobStepInfo) SetService(v string)`

SetService sets Service field to given value.


### GetSettleSeconds

`func (o *JobStepInfo) GetSettleSeconds() int32`

GetSettleSeconds returns the SettleSeconds field if non-nil, zero value otherwise.

### GetSettleSecondsOk

`func (o *JobStepInfo) GetSettleSecondsOk() (*int32, bool)`

GetSettleSecondsOk returns a tuple with the SettleSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSettleSeconds

`func (o *JobStepInfo) SetSettleSeconds(v int32)`

SetSettleSeconds sets SettleSeconds field to given value.


### GetTimeoutSeconds

`func (o *JobStepInfo) GetTimeoutSeconds() int32`

GetTimeoutSeconds returns the TimeoutSeconds field if non-nil, zero value otherwise.

### GetTimeoutSecondsOk

`func (o *JobStepInfo) GetTimeoutSecondsOk() (*int32, bool)`

GetTimeoutSecondsOk returns a tuple with the TimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimeoutSeconds

`func (o *JobStepInfo) SetTimeoutSeconds(v int32)`

SetTimeoutSeconds sets TimeoutSeconds field to given value.


### GetType

`func (o *JobStepInfo) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *JobStepInfo) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *JobStepInfo) SetType(v string)`

SetType sets Type field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


