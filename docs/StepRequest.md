# StepRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Arguments** | Pointer to **[]string** |  | [optional] 
**Operation** | Pointer to **string** |  | [optional] 
**RunAfterFailure** | **bool** |  | 
**Services** | Pointer to **[]string** |  | [optional] 
**SettleSeconds** | Pointer to **int32** |  | [optional] 
**TimeoutSeconds** | Pointer to **int32** |  | [optional] 
**Type** | **string** |  | 

## Methods

### NewStepRequest

`func NewStepRequest(runAfterFailure bool, type_ string, ) *StepRequest`

NewStepRequest instantiates a new StepRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStepRequestWithDefaults

`func NewStepRequestWithDefaults() *StepRequest`

NewStepRequestWithDefaults instantiates a new StepRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetArguments

`func (o *StepRequest) GetArguments() []string`

GetArguments returns the Arguments field if non-nil, zero value otherwise.

### GetArgumentsOk

`func (o *StepRequest) GetArgumentsOk() (*[]string, bool)`

GetArgumentsOk returns a tuple with the Arguments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArguments

`func (o *StepRequest) SetArguments(v []string)`

SetArguments sets Arguments field to given value.

### HasArguments

`func (o *StepRequest) HasArguments() bool`

HasArguments returns a boolean if a field has been set.

### GetOperation

`func (o *StepRequest) GetOperation() string`

GetOperation returns the Operation field if non-nil, zero value otherwise.

### GetOperationOk

`func (o *StepRequest) GetOperationOk() (*string, bool)`

GetOperationOk returns a tuple with the Operation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOperation

`func (o *StepRequest) SetOperation(v string)`

SetOperation sets Operation field to given value.

### HasOperation

`func (o *StepRequest) HasOperation() bool`

HasOperation returns a boolean if a field has been set.

### GetRunAfterFailure

`func (o *StepRequest) GetRunAfterFailure() bool`

GetRunAfterFailure returns the RunAfterFailure field if non-nil, zero value otherwise.

### GetRunAfterFailureOk

`func (o *StepRequest) GetRunAfterFailureOk() (*bool, bool)`

GetRunAfterFailureOk returns a tuple with the RunAfterFailure field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRunAfterFailure

`func (o *StepRequest) SetRunAfterFailure(v bool)`

SetRunAfterFailure sets RunAfterFailure field to given value.


### GetServices

`func (o *StepRequest) GetServices() []string`

GetServices returns the Services field if non-nil, zero value otherwise.

### GetServicesOk

`func (o *StepRequest) GetServicesOk() (*[]string, bool)`

GetServicesOk returns a tuple with the Services field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServices

`func (o *StepRequest) SetServices(v []string)`

SetServices sets Services field to given value.

### HasServices

`func (o *StepRequest) HasServices() bool`

HasServices returns a boolean if a field has been set.

### GetSettleSeconds

`func (o *StepRequest) GetSettleSeconds() int32`

GetSettleSeconds returns the SettleSeconds field if non-nil, zero value otherwise.

### GetSettleSecondsOk

`func (o *StepRequest) GetSettleSecondsOk() (*int32, bool)`

GetSettleSecondsOk returns a tuple with the SettleSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSettleSeconds

`func (o *StepRequest) SetSettleSeconds(v int32)`

SetSettleSeconds sets SettleSeconds field to given value.

### HasSettleSeconds

`func (o *StepRequest) HasSettleSeconds() bool`

HasSettleSeconds returns a boolean if a field has been set.

### GetTimeoutSeconds

`func (o *StepRequest) GetTimeoutSeconds() int32`

GetTimeoutSeconds returns the TimeoutSeconds field if non-nil, zero value otherwise.

### GetTimeoutSecondsOk

`func (o *StepRequest) GetTimeoutSecondsOk() (*int32, bool)`

GetTimeoutSecondsOk returns a tuple with the TimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimeoutSeconds

`func (o *StepRequest) SetTimeoutSeconds(v int32)`

SetTimeoutSeconds sets TimeoutSeconds field to given value.

### HasTimeoutSeconds

`func (o *StepRequest) HasTimeoutSeconds() bool`

HasTimeoutSeconds returns a boolean if a field has been set.

### GetType

`func (o *StepRequest) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *StepRequest) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *StepRequest) SetType(v string)`

SetType sets Type field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


