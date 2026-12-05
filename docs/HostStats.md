# HostStats

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CpuCores** | **NullableInt32** |  | 
**Load1** | **NullableFloat32** |  | 
**Load15** | **NullableFloat32** |  | 
**Load5** | **NullableFloat32** |  | 
**MemoryAvailableBytes** | **NullableUint64** |  | 
**MemoryTotalBytes** | **NullableUint64** |  | 

## Methods

### NewHostStats

`func NewHostStats(cpuCores NullableInt32, load1 NullableFloat32, load15 NullableFloat32, load5 NullableFloat32, memoryAvailableBytes NullableUint64, memoryTotalBytes NullableUint64, ) *HostStats`

NewHostStats instantiates a new HostStats object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewHostStatsWithDefaults

`func NewHostStatsWithDefaults() *HostStats`

NewHostStatsWithDefaults instantiates a new HostStats object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCpuCores

`func (o *HostStats) GetCpuCores() int32`

GetCpuCores returns the CpuCores field if non-nil, zero value otherwise.

### GetCpuCoresOk

`func (o *HostStats) GetCpuCoresOk() (*int32, bool)`

GetCpuCoresOk returns a tuple with the CpuCores field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCpuCores

`func (o *HostStats) SetCpuCores(v int32)`

SetCpuCores sets CpuCores field to given value.


### SetCpuCoresNil

`func (o *HostStats) SetCpuCoresNil(b bool)`

 SetCpuCoresNil sets the value for CpuCores to be an explicit nil

### UnsetCpuCores
`func (o *HostStats) UnsetCpuCores()`

UnsetCpuCores ensures that no value is present for CpuCores, not even an explicit nil
### GetLoad1

`func (o *HostStats) GetLoad1() float32`

GetLoad1 returns the Load1 field if non-nil, zero value otherwise.

### GetLoad1Ok

`func (o *HostStats) GetLoad1Ok() (*float32, bool)`

GetLoad1Ok returns a tuple with the Load1 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLoad1

`func (o *HostStats) SetLoad1(v float32)`

SetLoad1 sets Load1 field to given value.


### SetLoad1Nil

`func (o *HostStats) SetLoad1Nil(b bool)`

 SetLoad1Nil sets the value for Load1 to be an explicit nil

### UnsetLoad1
`func (o *HostStats) UnsetLoad1()`

UnsetLoad1 ensures that no value is present for Load1, not even an explicit nil
### GetLoad15

`func (o *HostStats) GetLoad15() float32`

GetLoad15 returns the Load15 field if non-nil, zero value otherwise.

### GetLoad15Ok

`func (o *HostStats) GetLoad15Ok() (*float32, bool)`

GetLoad15Ok returns a tuple with the Load15 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLoad15

`func (o *HostStats) SetLoad15(v float32)`

SetLoad15 sets Load15 field to given value.


### SetLoad15Nil

`func (o *HostStats) SetLoad15Nil(b bool)`

 SetLoad15Nil sets the value for Load15 to be an explicit nil

### UnsetLoad15
`func (o *HostStats) UnsetLoad15()`

UnsetLoad15 ensures that no value is present for Load15, not even an explicit nil
### GetLoad5

`func (o *HostStats) GetLoad5() float32`

GetLoad5 returns the Load5 field if non-nil, zero value otherwise.

### GetLoad5Ok

`func (o *HostStats) GetLoad5Ok() (*float32, bool)`

GetLoad5Ok returns a tuple with the Load5 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLoad5

`func (o *HostStats) SetLoad5(v float32)`

SetLoad5 sets Load5 field to given value.


### SetLoad5Nil

`func (o *HostStats) SetLoad5Nil(b bool)`

 SetLoad5Nil sets the value for Load5 to be an explicit nil

### UnsetLoad5
`func (o *HostStats) UnsetLoad5()`

UnsetLoad5 ensures that no value is present for Load5, not even an explicit nil
### GetMemoryAvailableBytes

`func (o *HostStats) GetMemoryAvailableBytes() uint64`

GetMemoryAvailableBytes returns the MemoryAvailableBytes field if non-nil, zero value otherwise.

### GetMemoryAvailableBytesOk

`func (o *HostStats) GetMemoryAvailableBytesOk() (*uint64, bool)`

GetMemoryAvailableBytesOk returns a tuple with the MemoryAvailableBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemoryAvailableBytes

`func (o *HostStats) SetMemoryAvailableBytes(v uint64)`

SetMemoryAvailableBytes sets MemoryAvailableBytes field to given value.


### SetMemoryAvailableBytesNil

`func (o *HostStats) SetMemoryAvailableBytesNil(b bool)`

 SetMemoryAvailableBytesNil sets the value for MemoryAvailableBytes to be an explicit nil

### UnsetMemoryAvailableBytes
`func (o *HostStats) UnsetMemoryAvailableBytes()`

UnsetMemoryAvailableBytes ensures that no value is present for MemoryAvailableBytes, not even an explicit nil
### GetMemoryTotalBytes

`func (o *HostStats) GetMemoryTotalBytes() uint64`

GetMemoryTotalBytes returns the MemoryTotalBytes field if non-nil, zero value otherwise.

### GetMemoryTotalBytesOk

`func (o *HostStats) GetMemoryTotalBytesOk() (*uint64, bool)`

GetMemoryTotalBytesOk returns a tuple with the MemoryTotalBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemoryTotalBytes

`func (o *HostStats) SetMemoryTotalBytes(v uint64)`

SetMemoryTotalBytes sets MemoryTotalBytes field to given value.


### SetMemoryTotalBytesNil

`func (o *HostStats) SetMemoryTotalBytesNil(b bool)`

 SetMemoryTotalBytesNil sets the value for MemoryTotalBytes to be an explicit nil

### UnsetMemoryTotalBytes
`func (o *HostStats) UnsetMemoryTotalBytes()`

UnsetMemoryTotalBytes ensures that no value is present for MemoryTotalBytes, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


