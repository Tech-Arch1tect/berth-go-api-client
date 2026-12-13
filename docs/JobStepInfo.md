# JobStepInfo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Arguments** | **[]string** |  | 
**Operation** | **string** |  | 
**RunAfterFailure** | **bool** |  | 
**Services** | **[]string** |  | 
**SettleSeconds** | **int32** |  | 
**TimeoutSeconds** | **int32** |  | 
**Type** | **string** |  | 

## Methods

### NewJobStepInfo

`func NewJobStepInfo(arguments []string, operation string, runAfterFailure bool, services []string, settleSeconds int32, timeoutSeconds int32, type_ string, ) *JobStepInfo`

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


### GetOperation

`func (o *JobStepInfo) GetOperation() string`

GetOperation returns the Operation field if non-nil, zero value otherwise.

### GetOperationOk

`func (o *JobStepInfo) GetOperationOk() (*string, bool)`

GetOperationOk returns a tuple with the Operation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOperation

`func (o *JobStepInfo) SetOperation(v string)`

SetOperation sets Operation field to given value.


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


### GetServices

`func (o *JobStepInfo) GetServices() []string`

GetServices returns the Services field if non-nil, zero value otherwise.

### GetServicesOk

`func (o *JobStepInfo) GetServicesOk() (*[]string, bool)`

GetServicesOk returns a tuple with the Services field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServices

`func (o *JobStepInfo) SetServices(v []string)`

SetServices sets Services field to given value.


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


