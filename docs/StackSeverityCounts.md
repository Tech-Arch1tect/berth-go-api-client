# StackSeverityCounts

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Critical** | **int32** |  | 
**High** | **int32** |  | 
**ScannedAt** | **time.Time** |  | 
**Server** | **string** |  | 
**Stack** | **string** |  | 

## Methods

### NewStackSeverityCounts

`func NewStackSeverityCounts(critical int32, high int32, scannedAt time.Time, server string, stack string, ) *StackSeverityCounts`

NewStackSeverityCounts instantiates a new StackSeverityCounts object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStackSeverityCountsWithDefaults

`func NewStackSeverityCountsWithDefaults() *StackSeverityCounts`

NewStackSeverityCountsWithDefaults instantiates a new StackSeverityCounts object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCritical

`func (o *StackSeverityCounts) GetCritical() int32`

GetCritical returns the Critical field if non-nil, zero value otherwise.

### GetCriticalOk

`func (o *StackSeverityCounts) GetCriticalOk() (*int32, bool)`

GetCriticalOk returns a tuple with the Critical field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCritical

`func (o *StackSeverityCounts) SetCritical(v int32)`

SetCritical sets Critical field to given value.


### GetHigh

`func (o *StackSeverityCounts) GetHigh() int32`

GetHigh returns the High field if non-nil, zero value otherwise.

### GetHighOk

`func (o *StackSeverityCounts) GetHighOk() (*int32, bool)`

GetHighOk returns a tuple with the High field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHigh

`func (o *StackSeverityCounts) SetHigh(v int32)`

SetHigh sets High field to given value.


### GetScannedAt

`func (o *StackSeverityCounts) GetScannedAt() time.Time`

GetScannedAt returns the ScannedAt field if non-nil, zero value otherwise.

### GetScannedAtOk

`func (o *StackSeverityCounts) GetScannedAtOk() (*time.Time, bool)`

GetScannedAtOk returns a tuple with the ScannedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScannedAt

`func (o *StackSeverityCounts) SetScannedAt(v time.Time)`

SetScannedAt sets ScannedAt field to given value.


### GetServer

`func (o *StackSeverityCounts) GetServer() string`

GetServer returns the Server field if non-nil, zero value otherwise.

### GetServerOk

`func (o *StackSeverityCounts) GetServerOk() (*string, bool)`

GetServerOk returns a tuple with the Server field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServer

`func (o *StackSeverityCounts) SetServer(v string)`

SetServer sets Server field to given value.


### GetStack

`func (o *StackSeverityCounts) GetStack() string`

GetStack returns the Stack field if non-nil, zero value otherwise.

### GetStackOk

`func (o *StackSeverityCounts) GetStackOk() (*string, bool)`

GetStackOk returns a tuple with the Stack field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStack

`func (o *StackSeverityCounts) SetStack(v string)`

SetStack sets Stack field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


