# JobRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CronExpression** | **string** |  | 
**DestinationIds** | **[]int32** |  | 
**Name** | **string** |  | 
**NotifyOn** | **string** |  | 
**Targets** | [**[]TargetRequest**](TargetRequest.md) |  | 
**Timezone** | **string** |  | 
**WindowEnd** | **string** |  | 

## Methods

### NewJobRequest

`func NewJobRequest(cronExpression string, destinationIds []int32, name string, notifyOn string, targets []TargetRequest, timezone string, windowEnd string, ) *JobRequest`

NewJobRequest instantiates a new JobRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewJobRequestWithDefaults

`func NewJobRequestWithDefaults() *JobRequest`

NewJobRequestWithDefaults instantiates a new JobRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCronExpression

`func (o *JobRequest) GetCronExpression() string`

GetCronExpression returns the CronExpression field if non-nil, zero value otherwise.

### GetCronExpressionOk

`func (o *JobRequest) GetCronExpressionOk() (*string, bool)`

GetCronExpressionOk returns a tuple with the CronExpression field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCronExpression

`func (o *JobRequest) SetCronExpression(v string)`

SetCronExpression sets CronExpression field to given value.


### GetDestinationIds

`func (o *JobRequest) GetDestinationIds() []int32`

GetDestinationIds returns the DestinationIds field if non-nil, zero value otherwise.

### GetDestinationIdsOk

`func (o *JobRequest) GetDestinationIdsOk() (*[]int32, bool)`

GetDestinationIdsOk returns a tuple with the DestinationIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationIds

`func (o *JobRequest) SetDestinationIds(v []int32)`

SetDestinationIds sets DestinationIds field to given value.


### GetName

`func (o *JobRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *JobRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *JobRequest) SetName(v string)`

SetName sets Name field to given value.


### GetNotifyOn

`func (o *JobRequest) GetNotifyOn() string`

GetNotifyOn returns the NotifyOn field if non-nil, zero value otherwise.

### GetNotifyOnOk

`func (o *JobRequest) GetNotifyOnOk() (*string, bool)`

GetNotifyOnOk returns a tuple with the NotifyOn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotifyOn

`func (o *JobRequest) SetNotifyOn(v string)`

SetNotifyOn sets NotifyOn field to given value.


### GetTargets

`func (o *JobRequest) GetTargets() []TargetRequest`

GetTargets returns the Targets field if non-nil, zero value otherwise.

### GetTargetsOk

`func (o *JobRequest) GetTargetsOk() (*[]TargetRequest, bool)`

GetTargetsOk returns a tuple with the Targets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargets

`func (o *JobRequest) SetTargets(v []TargetRequest)`

SetTargets sets Targets field to given value.


### GetTimezone

`func (o *JobRequest) GetTimezone() string`

GetTimezone returns the Timezone field if non-nil, zero value otherwise.

### GetTimezoneOk

`func (o *JobRequest) GetTimezoneOk() (*string, bool)`

GetTimezoneOk returns a tuple with the Timezone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimezone

`func (o *JobRequest) SetTimezone(v string)`

SetTimezone sets Timezone field to given value.


### GetWindowEnd

`func (o *JobRequest) GetWindowEnd() string`

GetWindowEnd returns the WindowEnd field if non-nil, zero value otherwise.

### GetWindowEndOk

`func (o *JobRequest) GetWindowEndOk() (*string, bool)`

GetWindowEndOk returns a tuple with the WindowEnd field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWindowEnd

`func (o *JobRequest) SetWindowEnd(v string)`

SetWindowEnd sets WindowEnd field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


