# ContainerStats

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BlockReadBytes** | **NullableUint64** |  | 
**BlockReadBytesPerSecond** | **NullableFloat32** |  | 
**BlockReadOps** | **NullableUint64** |  | 
**BlockWriteBytes** | **NullableUint64** |  | 
**BlockWriteBytesPerSecond** | **NullableFloat32** |  | 
**BlockWriteOps** | **NullableUint64** |  | 
**CpuLimitCores** | **NullableFloat32** |  | 
**CpuPercentOfHost** | **NullableFloat32** |  | 
**CpuPercentOfLimit** | **NullableFloat32** |  | 
**CpuSystemSeconds** | **NullableFloat32** |  | 
**CpuThrottledPercent** | **NullableFloat32** |  | 
**CpuUsageCores** | **NullableFloat32** |  | 
**CpuUserSeconds** | **NullableFloat32** |  | 
**MemoryAnonBytes** | **NullableUint64** |  | 
**MemoryCurrentBytes** | **NullableUint64** |  | 
**MemoryFileBytes** | **NullableUint64** |  | 
**MemoryInactiveFileBytes** | **NullableUint64** |  | 
**MemoryLimitBytes** | **NullableUint64** |  | 
**MemoryLimitHits** | **NullableUint64** |  | 
**MemoryPeakBytes** | **NullableUint64** |  | 
**MemoryPercentOfHost** | **NullableFloat32** |  | 
**MemoryPercentOfLimit** | **NullableFloat32** |  | 
**MemorySwapBytes** | **NullableUint64** |  | 
**MemoryWorkingSetBytes** | **NullableUint64** |  | 
**Name** | **string** |  | 
**NetworkRxBytes** | **NullableUint64** |  | 
**NetworkRxBytesPerSecond** | **NullableFloat32** |  | 
**NetworkRxPackets** | **NullableUint64** |  | 
**NetworkTxBytes** | **NullableUint64** |  | 
**NetworkTxBytesPerSecond** | **NullableFloat32** |  | 
**NetworkTxPackets** | **NullableUint64** |  | 
**OomKills** | **NullableUint64** |  | 
**PageFaults** | **NullableUint64** |  | 
**PageMajorFaults** | **NullableUint64** |  | 
**ServiceName** | **string** |  | 
**StartedAt** | **NullableTime** |  | 
**State** | **string** |  | 

## Methods

### NewContainerStats

`func NewContainerStats(blockReadBytes NullableUint64, blockReadBytesPerSecond NullableFloat32, blockReadOps NullableUint64, blockWriteBytes NullableUint64, blockWriteBytesPerSecond NullableFloat32, blockWriteOps NullableUint64, cpuLimitCores NullableFloat32, cpuPercentOfHost NullableFloat32, cpuPercentOfLimit NullableFloat32, cpuSystemSeconds NullableFloat32, cpuThrottledPercent NullableFloat32, cpuUsageCores NullableFloat32, cpuUserSeconds NullableFloat32, memoryAnonBytes NullableUint64, memoryCurrentBytes NullableUint64, memoryFileBytes NullableUint64, memoryInactiveFileBytes NullableUint64, memoryLimitBytes NullableUint64, memoryLimitHits NullableUint64, memoryPeakBytes NullableUint64, memoryPercentOfHost NullableFloat32, memoryPercentOfLimit NullableFloat32, memorySwapBytes NullableUint64, memoryWorkingSetBytes NullableUint64, name string, networkRxBytes NullableUint64, networkRxBytesPerSecond NullableFloat32, networkRxPackets NullableUint64, networkTxBytes NullableUint64, networkTxBytesPerSecond NullableFloat32, networkTxPackets NullableUint64, oomKills NullableUint64, pageFaults NullableUint64, pageMajorFaults NullableUint64, serviceName string, startedAt NullableTime, state string, ) *ContainerStats`

NewContainerStats instantiates a new ContainerStats object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewContainerStatsWithDefaults

`func NewContainerStatsWithDefaults() *ContainerStats`

NewContainerStatsWithDefaults instantiates a new ContainerStats object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBlockReadBytes

`func (o *ContainerStats) GetBlockReadBytes() uint64`

GetBlockReadBytes returns the BlockReadBytes field if non-nil, zero value otherwise.

### GetBlockReadBytesOk

`func (o *ContainerStats) GetBlockReadBytesOk() (*uint64, bool)`

GetBlockReadBytesOk returns a tuple with the BlockReadBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBlockReadBytes

`func (o *ContainerStats) SetBlockReadBytes(v uint64)`

SetBlockReadBytes sets BlockReadBytes field to given value.


### SetBlockReadBytesNil

`func (o *ContainerStats) SetBlockReadBytesNil(b bool)`

 SetBlockReadBytesNil sets the value for BlockReadBytes to be an explicit nil

### UnsetBlockReadBytes
`func (o *ContainerStats) UnsetBlockReadBytes()`

UnsetBlockReadBytes ensures that no value is present for BlockReadBytes, not even an explicit nil
### GetBlockReadBytesPerSecond

`func (o *ContainerStats) GetBlockReadBytesPerSecond() float32`

GetBlockReadBytesPerSecond returns the BlockReadBytesPerSecond field if non-nil, zero value otherwise.

### GetBlockReadBytesPerSecondOk

`func (o *ContainerStats) GetBlockReadBytesPerSecondOk() (*float32, bool)`

GetBlockReadBytesPerSecondOk returns a tuple with the BlockReadBytesPerSecond field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBlockReadBytesPerSecond

`func (o *ContainerStats) SetBlockReadBytesPerSecond(v float32)`

SetBlockReadBytesPerSecond sets BlockReadBytesPerSecond field to given value.


### SetBlockReadBytesPerSecondNil

`func (o *ContainerStats) SetBlockReadBytesPerSecondNil(b bool)`

 SetBlockReadBytesPerSecondNil sets the value for BlockReadBytesPerSecond to be an explicit nil

### UnsetBlockReadBytesPerSecond
`func (o *ContainerStats) UnsetBlockReadBytesPerSecond()`

UnsetBlockReadBytesPerSecond ensures that no value is present for BlockReadBytesPerSecond, not even an explicit nil
### GetBlockReadOps

`func (o *ContainerStats) GetBlockReadOps() uint64`

GetBlockReadOps returns the BlockReadOps field if non-nil, zero value otherwise.

### GetBlockReadOpsOk

`func (o *ContainerStats) GetBlockReadOpsOk() (*uint64, bool)`

GetBlockReadOpsOk returns a tuple with the BlockReadOps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBlockReadOps

`func (o *ContainerStats) SetBlockReadOps(v uint64)`

SetBlockReadOps sets BlockReadOps field to given value.


### SetBlockReadOpsNil

`func (o *ContainerStats) SetBlockReadOpsNil(b bool)`

 SetBlockReadOpsNil sets the value for BlockReadOps to be an explicit nil

### UnsetBlockReadOps
`func (o *ContainerStats) UnsetBlockReadOps()`

UnsetBlockReadOps ensures that no value is present for BlockReadOps, not even an explicit nil
### GetBlockWriteBytes

`func (o *ContainerStats) GetBlockWriteBytes() uint64`

GetBlockWriteBytes returns the BlockWriteBytes field if non-nil, zero value otherwise.

### GetBlockWriteBytesOk

`func (o *ContainerStats) GetBlockWriteBytesOk() (*uint64, bool)`

GetBlockWriteBytesOk returns a tuple with the BlockWriteBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBlockWriteBytes

`func (o *ContainerStats) SetBlockWriteBytes(v uint64)`

SetBlockWriteBytes sets BlockWriteBytes field to given value.


### SetBlockWriteBytesNil

`func (o *ContainerStats) SetBlockWriteBytesNil(b bool)`

 SetBlockWriteBytesNil sets the value for BlockWriteBytes to be an explicit nil

### UnsetBlockWriteBytes
`func (o *ContainerStats) UnsetBlockWriteBytes()`

UnsetBlockWriteBytes ensures that no value is present for BlockWriteBytes, not even an explicit nil
### GetBlockWriteBytesPerSecond

`func (o *ContainerStats) GetBlockWriteBytesPerSecond() float32`

GetBlockWriteBytesPerSecond returns the BlockWriteBytesPerSecond field if non-nil, zero value otherwise.

### GetBlockWriteBytesPerSecondOk

`func (o *ContainerStats) GetBlockWriteBytesPerSecondOk() (*float32, bool)`

GetBlockWriteBytesPerSecondOk returns a tuple with the BlockWriteBytesPerSecond field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBlockWriteBytesPerSecond

`func (o *ContainerStats) SetBlockWriteBytesPerSecond(v float32)`

SetBlockWriteBytesPerSecond sets BlockWriteBytesPerSecond field to given value.


### SetBlockWriteBytesPerSecondNil

`func (o *ContainerStats) SetBlockWriteBytesPerSecondNil(b bool)`

 SetBlockWriteBytesPerSecondNil sets the value for BlockWriteBytesPerSecond to be an explicit nil

### UnsetBlockWriteBytesPerSecond
`func (o *ContainerStats) UnsetBlockWriteBytesPerSecond()`

UnsetBlockWriteBytesPerSecond ensures that no value is present for BlockWriteBytesPerSecond, not even an explicit nil
### GetBlockWriteOps

`func (o *ContainerStats) GetBlockWriteOps() uint64`

GetBlockWriteOps returns the BlockWriteOps field if non-nil, zero value otherwise.

### GetBlockWriteOpsOk

`func (o *ContainerStats) GetBlockWriteOpsOk() (*uint64, bool)`

GetBlockWriteOpsOk returns a tuple with the BlockWriteOps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBlockWriteOps

`func (o *ContainerStats) SetBlockWriteOps(v uint64)`

SetBlockWriteOps sets BlockWriteOps field to given value.


### SetBlockWriteOpsNil

`func (o *ContainerStats) SetBlockWriteOpsNil(b bool)`

 SetBlockWriteOpsNil sets the value for BlockWriteOps to be an explicit nil

### UnsetBlockWriteOps
`func (o *ContainerStats) UnsetBlockWriteOps()`

UnsetBlockWriteOps ensures that no value is present for BlockWriteOps, not even an explicit nil
### GetCpuLimitCores

`func (o *ContainerStats) GetCpuLimitCores() float32`

GetCpuLimitCores returns the CpuLimitCores field if non-nil, zero value otherwise.

### GetCpuLimitCoresOk

`func (o *ContainerStats) GetCpuLimitCoresOk() (*float32, bool)`

GetCpuLimitCoresOk returns a tuple with the CpuLimitCores field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCpuLimitCores

`func (o *ContainerStats) SetCpuLimitCores(v float32)`

SetCpuLimitCores sets CpuLimitCores field to given value.


### SetCpuLimitCoresNil

`func (o *ContainerStats) SetCpuLimitCoresNil(b bool)`

 SetCpuLimitCoresNil sets the value for CpuLimitCores to be an explicit nil

### UnsetCpuLimitCores
`func (o *ContainerStats) UnsetCpuLimitCores()`

UnsetCpuLimitCores ensures that no value is present for CpuLimitCores, not even an explicit nil
### GetCpuPercentOfHost

`func (o *ContainerStats) GetCpuPercentOfHost() float32`

GetCpuPercentOfHost returns the CpuPercentOfHost field if non-nil, zero value otherwise.

### GetCpuPercentOfHostOk

`func (o *ContainerStats) GetCpuPercentOfHostOk() (*float32, bool)`

GetCpuPercentOfHostOk returns a tuple with the CpuPercentOfHost field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCpuPercentOfHost

`func (o *ContainerStats) SetCpuPercentOfHost(v float32)`

SetCpuPercentOfHost sets CpuPercentOfHost field to given value.


### SetCpuPercentOfHostNil

`func (o *ContainerStats) SetCpuPercentOfHostNil(b bool)`

 SetCpuPercentOfHostNil sets the value for CpuPercentOfHost to be an explicit nil

### UnsetCpuPercentOfHost
`func (o *ContainerStats) UnsetCpuPercentOfHost()`

UnsetCpuPercentOfHost ensures that no value is present for CpuPercentOfHost, not even an explicit nil
### GetCpuPercentOfLimit

`func (o *ContainerStats) GetCpuPercentOfLimit() float32`

GetCpuPercentOfLimit returns the CpuPercentOfLimit field if non-nil, zero value otherwise.

### GetCpuPercentOfLimitOk

`func (o *ContainerStats) GetCpuPercentOfLimitOk() (*float32, bool)`

GetCpuPercentOfLimitOk returns a tuple with the CpuPercentOfLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCpuPercentOfLimit

`func (o *ContainerStats) SetCpuPercentOfLimit(v float32)`

SetCpuPercentOfLimit sets CpuPercentOfLimit field to given value.


### SetCpuPercentOfLimitNil

`func (o *ContainerStats) SetCpuPercentOfLimitNil(b bool)`

 SetCpuPercentOfLimitNil sets the value for CpuPercentOfLimit to be an explicit nil

### UnsetCpuPercentOfLimit
`func (o *ContainerStats) UnsetCpuPercentOfLimit()`

UnsetCpuPercentOfLimit ensures that no value is present for CpuPercentOfLimit, not even an explicit nil
### GetCpuSystemSeconds

`func (o *ContainerStats) GetCpuSystemSeconds() float32`

GetCpuSystemSeconds returns the CpuSystemSeconds field if non-nil, zero value otherwise.

### GetCpuSystemSecondsOk

`func (o *ContainerStats) GetCpuSystemSecondsOk() (*float32, bool)`

GetCpuSystemSecondsOk returns a tuple with the CpuSystemSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCpuSystemSeconds

`func (o *ContainerStats) SetCpuSystemSeconds(v float32)`

SetCpuSystemSeconds sets CpuSystemSeconds field to given value.


### SetCpuSystemSecondsNil

`func (o *ContainerStats) SetCpuSystemSecondsNil(b bool)`

 SetCpuSystemSecondsNil sets the value for CpuSystemSeconds to be an explicit nil

### UnsetCpuSystemSeconds
`func (o *ContainerStats) UnsetCpuSystemSeconds()`

UnsetCpuSystemSeconds ensures that no value is present for CpuSystemSeconds, not even an explicit nil
### GetCpuThrottledPercent

`func (o *ContainerStats) GetCpuThrottledPercent() float32`

GetCpuThrottledPercent returns the CpuThrottledPercent field if non-nil, zero value otherwise.

### GetCpuThrottledPercentOk

`func (o *ContainerStats) GetCpuThrottledPercentOk() (*float32, bool)`

GetCpuThrottledPercentOk returns a tuple with the CpuThrottledPercent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCpuThrottledPercent

`func (o *ContainerStats) SetCpuThrottledPercent(v float32)`

SetCpuThrottledPercent sets CpuThrottledPercent field to given value.


### SetCpuThrottledPercentNil

`func (o *ContainerStats) SetCpuThrottledPercentNil(b bool)`

 SetCpuThrottledPercentNil sets the value for CpuThrottledPercent to be an explicit nil

### UnsetCpuThrottledPercent
`func (o *ContainerStats) UnsetCpuThrottledPercent()`

UnsetCpuThrottledPercent ensures that no value is present for CpuThrottledPercent, not even an explicit nil
### GetCpuUsageCores

`func (o *ContainerStats) GetCpuUsageCores() float32`

GetCpuUsageCores returns the CpuUsageCores field if non-nil, zero value otherwise.

### GetCpuUsageCoresOk

`func (o *ContainerStats) GetCpuUsageCoresOk() (*float32, bool)`

GetCpuUsageCoresOk returns a tuple with the CpuUsageCores field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCpuUsageCores

`func (o *ContainerStats) SetCpuUsageCores(v float32)`

SetCpuUsageCores sets CpuUsageCores field to given value.


### SetCpuUsageCoresNil

`func (o *ContainerStats) SetCpuUsageCoresNil(b bool)`

 SetCpuUsageCoresNil sets the value for CpuUsageCores to be an explicit nil

### UnsetCpuUsageCores
`func (o *ContainerStats) UnsetCpuUsageCores()`

UnsetCpuUsageCores ensures that no value is present for CpuUsageCores, not even an explicit nil
### GetCpuUserSeconds

`func (o *ContainerStats) GetCpuUserSeconds() float32`

GetCpuUserSeconds returns the CpuUserSeconds field if non-nil, zero value otherwise.

### GetCpuUserSecondsOk

`func (o *ContainerStats) GetCpuUserSecondsOk() (*float32, bool)`

GetCpuUserSecondsOk returns a tuple with the CpuUserSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCpuUserSeconds

`func (o *ContainerStats) SetCpuUserSeconds(v float32)`

SetCpuUserSeconds sets CpuUserSeconds field to given value.


### SetCpuUserSecondsNil

`func (o *ContainerStats) SetCpuUserSecondsNil(b bool)`

 SetCpuUserSecondsNil sets the value for CpuUserSeconds to be an explicit nil

### UnsetCpuUserSeconds
`func (o *ContainerStats) UnsetCpuUserSeconds()`

UnsetCpuUserSeconds ensures that no value is present for CpuUserSeconds, not even an explicit nil
### GetMemoryAnonBytes

`func (o *ContainerStats) GetMemoryAnonBytes() uint64`

GetMemoryAnonBytes returns the MemoryAnonBytes field if non-nil, zero value otherwise.

### GetMemoryAnonBytesOk

`func (o *ContainerStats) GetMemoryAnonBytesOk() (*uint64, bool)`

GetMemoryAnonBytesOk returns a tuple with the MemoryAnonBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemoryAnonBytes

`func (o *ContainerStats) SetMemoryAnonBytes(v uint64)`

SetMemoryAnonBytes sets MemoryAnonBytes field to given value.


### SetMemoryAnonBytesNil

`func (o *ContainerStats) SetMemoryAnonBytesNil(b bool)`

 SetMemoryAnonBytesNil sets the value for MemoryAnonBytes to be an explicit nil

### UnsetMemoryAnonBytes
`func (o *ContainerStats) UnsetMemoryAnonBytes()`

UnsetMemoryAnonBytes ensures that no value is present for MemoryAnonBytes, not even an explicit nil
### GetMemoryCurrentBytes

`func (o *ContainerStats) GetMemoryCurrentBytes() uint64`

GetMemoryCurrentBytes returns the MemoryCurrentBytes field if non-nil, zero value otherwise.

### GetMemoryCurrentBytesOk

`func (o *ContainerStats) GetMemoryCurrentBytesOk() (*uint64, bool)`

GetMemoryCurrentBytesOk returns a tuple with the MemoryCurrentBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemoryCurrentBytes

`func (o *ContainerStats) SetMemoryCurrentBytes(v uint64)`

SetMemoryCurrentBytes sets MemoryCurrentBytes field to given value.


### SetMemoryCurrentBytesNil

`func (o *ContainerStats) SetMemoryCurrentBytesNil(b bool)`

 SetMemoryCurrentBytesNil sets the value for MemoryCurrentBytes to be an explicit nil

### UnsetMemoryCurrentBytes
`func (o *ContainerStats) UnsetMemoryCurrentBytes()`

UnsetMemoryCurrentBytes ensures that no value is present for MemoryCurrentBytes, not even an explicit nil
### GetMemoryFileBytes

`func (o *ContainerStats) GetMemoryFileBytes() uint64`

GetMemoryFileBytes returns the MemoryFileBytes field if non-nil, zero value otherwise.

### GetMemoryFileBytesOk

`func (o *ContainerStats) GetMemoryFileBytesOk() (*uint64, bool)`

GetMemoryFileBytesOk returns a tuple with the MemoryFileBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemoryFileBytes

`func (o *ContainerStats) SetMemoryFileBytes(v uint64)`

SetMemoryFileBytes sets MemoryFileBytes field to given value.


### SetMemoryFileBytesNil

`func (o *ContainerStats) SetMemoryFileBytesNil(b bool)`

 SetMemoryFileBytesNil sets the value for MemoryFileBytes to be an explicit nil

### UnsetMemoryFileBytes
`func (o *ContainerStats) UnsetMemoryFileBytes()`

UnsetMemoryFileBytes ensures that no value is present for MemoryFileBytes, not even an explicit nil
### GetMemoryInactiveFileBytes

`func (o *ContainerStats) GetMemoryInactiveFileBytes() uint64`

GetMemoryInactiveFileBytes returns the MemoryInactiveFileBytes field if non-nil, zero value otherwise.

### GetMemoryInactiveFileBytesOk

`func (o *ContainerStats) GetMemoryInactiveFileBytesOk() (*uint64, bool)`

GetMemoryInactiveFileBytesOk returns a tuple with the MemoryInactiveFileBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemoryInactiveFileBytes

`func (o *ContainerStats) SetMemoryInactiveFileBytes(v uint64)`

SetMemoryInactiveFileBytes sets MemoryInactiveFileBytes field to given value.


### SetMemoryInactiveFileBytesNil

`func (o *ContainerStats) SetMemoryInactiveFileBytesNil(b bool)`

 SetMemoryInactiveFileBytesNil sets the value for MemoryInactiveFileBytes to be an explicit nil

### UnsetMemoryInactiveFileBytes
`func (o *ContainerStats) UnsetMemoryInactiveFileBytes()`

UnsetMemoryInactiveFileBytes ensures that no value is present for MemoryInactiveFileBytes, not even an explicit nil
### GetMemoryLimitBytes

`func (o *ContainerStats) GetMemoryLimitBytes() uint64`

GetMemoryLimitBytes returns the MemoryLimitBytes field if non-nil, zero value otherwise.

### GetMemoryLimitBytesOk

`func (o *ContainerStats) GetMemoryLimitBytesOk() (*uint64, bool)`

GetMemoryLimitBytesOk returns a tuple with the MemoryLimitBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemoryLimitBytes

`func (o *ContainerStats) SetMemoryLimitBytes(v uint64)`

SetMemoryLimitBytes sets MemoryLimitBytes field to given value.


### SetMemoryLimitBytesNil

`func (o *ContainerStats) SetMemoryLimitBytesNil(b bool)`

 SetMemoryLimitBytesNil sets the value for MemoryLimitBytes to be an explicit nil

### UnsetMemoryLimitBytes
`func (o *ContainerStats) UnsetMemoryLimitBytes()`

UnsetMemoryLimitBytes ensures that no value is present for MemoryLimitBytes, not even an explicit nil
### GetMemoryLimitHits

`func (o *ContainerStats) GetMemoryLimitHits() uint64`

GetMemoryLimitHits returns the MemoryLimitHits field if non-nil, zero value otherwise.

### GetMemoryLimitHitsOk

`func (o *ContainerStats) GetMemoryLimitHitsOk() (*uint64, bool)`

GetMemoryLimitHitsOk returns a tuple with the MemoryLimitHits field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemoryLimitHits

`func (o *ContainerStats) SetMemoryLimitHits(v uint64)`

SetMemoryLimitHits sets MemoryLimitHits field to given value.


### SetMemoryLimitHitsNil

`func (o *ContainerStats) SetMemoryLimitHitsNil(b bool)`

 SetMemoryLimitHitsNil sets the value for MemoryLimitHits to be an explicit nil

### UnsetMemoryLimitHits
`func (o *ContainerStats) UnsetMemoryLimitHits()`

UnsetMemoryLimitHits ensures that no value is present for MemoryLimitHits, not even an explicit nil
### GetMemoryPeakBytes

`func (o *ContainerStats) GetMemoryPeakBytes() uint64`

GetMemoryPeakBytes returns the MemoryPeakBytes field if non-nil, zero value otherwise.

### GetMemoryPeakBytesOk

`func (o *ContainerStats) GetMemoryPeakBytesOk() (*uint64, bool)`

GetMemoryPeakBytesOk returns a tuple with the MemoryPeakBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemoryPeakBytes

`func (o *ContainerStats) SetMemoryPeakBytes(v uint64)`

SetMemoryPeakBytes sets MemoryPeakBytes field to given value.


### SetMemoryPeakBytesNil

`func (o *ContainerStats) SetMemoryPeakBytesNil(b bool)`

 SetMemoryPeakBytesNil sets the value for MemoryPeakBytes to be an explicit nil

### UnsetMemoryPeakBytes
`func (o *ContainerStats) UnsetMemoryPeakBytes()`

UnsetMemoryPeakBytes ensures that no value is present for MemoryPeakBytes, not even an explicit nil
### GetMemoryPercentOfHost

`func (o *ContainerStats) GetMemoryPercentOfHost() float32`

GetMemoryPercentOfHost returns the MemoryPercentOfHost field if non-nil, zero value otherwise.

### GetMemoryPercentOfHostOk

`func (o *ContainerStats) GetMemoryPercentOfHostOk() (*float32, bool)`

GetMemoryPercentOfHostOk returns a tuple with the MemoryPercentOfHost field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemoryPercentOfHost

`func (o *ContainerStats) SetMemoryPercentOfHost(v float32)`

SetMemoryPercentOfHost sets MemoryPercentOfHost field to given value.


### SetMemoryPercentOfHostNil

`func (o *ContainerStats) SetMemoryPercentOfHostNil(b bool)`

 SetMemoryPercentOfHostNil sets the value for MemoryPercentOfHost to be an explicit nil

### UnsetMemoryPercentOfHost
`func (o *ContainerStats) UnsetMemoryPercentOfHost()`

UnsetMemoryPercentOfHost ensures that no value is present for MemoryPercentOfHost, not even an explicit nil
### GetMemoryPercentOfLimit

`func (o *ContainerStats) GetMemoryPercentOfLimit() float32`

GetMemoryPercentOfLimit returns the MemoryPercentOfLimit field if non-nil, zero value otherwise.

### GetMemoryPercentOfLimitOk

`func (o *ContainerStats) GetMemoryPercentOfLimitOk() (*float32, bool)`

GetMemoryPercentOfLimitOk returns a tuple with the MemoryPercentOfLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemoryPercentOfLimit

`func (o *ContainerStats) SetMemoryPercentOfLimit(v float32)`

SetMemoryPercentOfLimit sets MemoryPercentOfLimit field to given value.


### SetMemoryPercentOfLimitNil

`func (o *ContainerStats) SetMemoryPercentOfLimitNil(b bool)`

 SetMemoryPercentOfLimitNil sets the value for MemoryPercentOfLimit to be an explicit nil

### UnsetMemoryPercentOfLimit
`func (o *ContainerStats) UnsetMemoryPercentOfLimit()`

UnsetMemoryPercentOfLimit ensures that no value is present for MemoryPercentOfLimit, not even an explicit nil
### GetMemorySwapBytes

`func (o *ContainerStats) GetMemorySwapBytes() uint64`

GetMemorySwapBytes returns the MemorySwapBytes field if non-nil, zero value otherwise.

### GetMemorySwapBytesOk

`func (o *ContainerStats) GetMemorySwapBytesOk() (*uint64, bool)`

GetMemorySwapBytesOk returns a tuple with the MemorySwapBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemorySwapBytes

`func (o *ContainerStats) SetMemorySwapBytes(v uint64)`

SetMemorySwapBytes sets MemorySwapBytes field to given value.


### SetMemorySwapBytesNil

`func (o *ContainerStats) SetMemorySwapBytesNil(b bool)`

 SetMemorySwapBytesNil sets the value for MemorySwapBytes to be an explicit nil

### UnsetMemorySwapBytes
`func (o *ContainerStats) UnsetMemorySwapBytes()`

UnsetMemorySwapBytes ensures that no value is present for MemorySwapBytes, not even an explicit nil
### GetMemoryWorkingSetBytes

`func (o *ContainerStats) GetMemoryWorkingSetBytes() uint64`

GetMemoryWorkingSetBytes returns the MemoryWorkingSetBytes field if non-nil, zero value otherwise.

### GetMemoryWorkingSetBytesOk

`func (o *ContainerStats) GetMemoryWorkingSetBytesOk() (*uint64, bool)`

GetMemoryWorkingSetBytesOk returns a tuple with the MemoryWorkingSetBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemoryWorkingSetBytes

`func (o *ContainerStats) SetMemoryWorkingSetBytes(v uint64)`

SetMemoryWorkingSetBytes sets MemoryWorkingSetBytes field to given value.


### SetMemoryWorkingSetBytesNil

`func (o *ContainerStats) SetMemoryWorkingSetBytesNil(b bool)`

 SetMemoryWorkingSetBytesNil sets the value for MemoryWorkingSetBytes to be an explicit nil

### UnsetMemoryWorkingSetBytes
`func (o *ContainerStats) UnsetMemoryWorkingSetBytes()`

UnsetMemoryWorkingSetBytes ensures that no value is present for MemoryWorkingSetBytes, not even an explicit nil
### GetName

`func (o *ContainerStats) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ContainerStats) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ContainerStats) SetName(v string)`

SetName sets Name field to given value.


### GetNetworkRxBytes

`func (o *ContainerStats) GetNetworkRxBytes() uint64`

GetNetworkRxBytes returns the NetworkRxBytes field if non-nil, zero value otherwise.

### GetNetworkRxBytesOk

`func (o *ContainerStats) GetNetworkRxBytesOk() (*uint64, bool)`

GetNetworkRxBytesOk returns a tuple with the NetworkRxBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkRxBytes

`func (o *ContainerStats) SetNetworkRxBytes(v uint64)`

SetNetworkRxBytes sets NetworkRxBytes field to given value.


### SetNetworkRxBytesNil

`func (o *ContainerStats) SetNetworkRxBytesNil(b bool)`

 SetNetworkRxBytesNil sets the value for NetworkRxBytes to be an explicit nil

### UnsetNetworkRxBytes
`func (o *ContainerStats) UnsetNetworkRxBytes()`

UnsetNetworkRxBytes ensures that no value is present for NetworkRxBytes, not even an explicit nil
### GetNetworkRxBytesPerSecond

`func (o *ContainerStats) GetNetworkRxBytesPerSecond() float32`

GetNetworkRxBytesPerSecond returns the NetworkRxBytesPerSecond field if non-nil, zero value otherwise.

### GetNetworkRxBytesPerSecondOk

`func (o *ContainerStats) GetNetworkRxBytesPerSecondOk() (*float32, bool)`

GetNetworkRxBytesPerSecondOk returns a tuple with the NetworkRxBytesPerSecond field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkRxBytesPerSecond

`func (o *ContainerStats) SetNetworkRxBytesPerSecond(v float32)`

SetNetworkRxBytesPerSecond sets NetworkRxBytesPerSecond field to given value.


### SetNetworkRxBytesPerSecondNil

`func (o *ContainerStats) SetNetworkRxBytesPerSecondNil(b bool)`

 SetNetworkRxBytesPerSecondNil sets the value for NetworkRxBytesPerSecond to be an explicit nil

### UnsetNetworkRxBytesPerSecond
`func (o *ContainerStats) UnsetNetworkRxBytesPerSecond()`

UnsetNetworkRxBytesPerSecond ensures that no value is present for NetworkRxBytesPerSecond, not even an explicit nil
### GetNetworkRxPackets

`func (o *ContainerStats) GetNetworkRxPackets() uint64`

GetNetworkRxPackets returns the NetworkRxPackets field if non-nil, zero value otherwise.

### GetNetworkRxPacketsOk

`func (o *ContainerStats) GetNetworkRxPacketsOk() (*uint64, bool)`

GetNetworkRxPacketsOk returns a tuple with the NetworkRxPackets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkRxPackets

`func (o *ContainerStats) SetNetworkRxPackets(v uint64)`

SetNetworkRxPackets sets NetworkRxPackets field to given value.


### SetNetworkRxPacketsNil

`func (o *ContainerStats) SetNetworkRxPacketsNil(b bool)`

 SetNetworkRxPacketsNil sets the value for NetworkRxPackets to be an explicit nil

### UnsetNetworkRxPackets
`func (o *ContainerStats) UnsetNetworkRxPackets()`

UnsetNetworkRxPackets ensures that no value is present for NetworkRxPackets, not even an explicit nil
### GetNetworkTxBytes

`func (o *ContainerStats) GetNetworkTxBytes() uint64`

GetNetworkTxBytes returns the NetworkTxBytes field if non-nil, zero value otherwise.

### GetNetworkTxBytesOk

`func (o *ContainerStats) GetNetworkTxBytesOk() (*uint64, bool)`

GetNetworkTxBytesOk returns a tuple with the NetworkTxBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkTxBytes

`func (o *ContainerStats) SetNetworkTxBytes(v uint64)`

SetNetworkTxBytes sets NetworkTxBytes field to given value.


### SetNetworkTxBytesNil

`func (o *ContainerStats) SetNetworkTxBytesNil(b bool)`

 SetNetworkTxBytesNil sets the value for NetworkTxBytes to be an explicit nil

### UnsetNetworkTxBytes
`func (o *ContainerStats) UnsetNetworkTxBytes()`

UnsetNetworkTxBytes ensures that no value is present for NetworkTxBytes, not even an explicit nil
### GetNetworkTxBytesPerSecond

`func (o *ContainerStats) GetNetworkTxBytesPerSecond() float32`

GetNetworkTxBytesPerSecond returns the NetworkTxBytesPerSecond field if non-nil, zero value otherwise.

### GetNetworkTxBytesPerSecondOk

`func (o *ContainerStats) GetNetworkTxBytesPerSecondOk() (*float32, bool)`

GetNetworkTxBytesPerSecondOk returns a tuple with the NetworkTxBytesPerSecond field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkTxBytesPerSecond

`func (o *ContainerStats) SetNetworkTxBytesPerSecond(v float32)`

SetNetworkTxBytesPerSecond sets NetworkTxBytesPerSecond field to given value.


### SetNetworkTxBytesPerSecondNil

`func (o *ContainerStats) SetNetworkTxBytesPerSecondNil(b bool)`

 SetNetworkTxBytesPerSecondNil sets the value for NetworkTxBytesPerSecond to be an explicit nil

### UnsetNetworkTxBytesPerSecond
`func (o *ContainerStats) UnsetNetworkTxBytesPerSecond()`

UnsetNetworkTxBytesPerSecond ensures that no value is present for NetworkTxBytesPerSecond, not even an explicit nil
### GetNetworkTxPackets

`func (o *ContainerStats) GetNetworkTxPackets() uint64`

GetNetworkTxPackets returns the NetworkTxPackets field if non-nil, zero value otherwise.

### GetNetworkTxPacketsOk

`func (o *ContainerStats) GetNetworkTxPacketsOk() (*uint64, bool)`

GetNetworkTxPacketsOk returns a tuple with the NetworkTxPackets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkTxPackets

`func (o *ContainerStats) SetNetworkTxPackets(v uint64)`

SetNetworkTxPackets sets NetworkTxPackets field to given value.


### SetNetworkTxPacketsNil

`func (o *ContainerStats) SetNetworkTxPacketsNil(b bool)`

 SetNetworkTxPacketsNil sets the value for NetworkTxPackets to be an explicit nil

### UnsetNetworkTxPackets
`func (o *ContainerStats) UnsetNetworkTxPackets()`

UnsetNetworkTxPackets ensures that no value is present for NetworkTxPackets, not even an explicit nil
### GetOomKills

`func (o *ContainerStats) GetOomKills() uint64`

GetOomKills returns the OomKills field if non-nil, zero value otherwise.

### GetOomKillsOk

`func (o *ContainerStats) GetOomKillsOk() (*uint64, bool)`

GetOomKillsOk returns a tuple with the OomKills field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOomKills

`func (o *ContainerStats) SetOomKills(v uint64)`

SetOomKills sets OomKills field to given value.


### SetOomKillsNil

`func (o *ContainerStats) SetOomKillsNil(b bool)`

 SetOomKillsNil sets the value for OomKills to be an explicit nil

### UnsetOomKills
`func (o *ContainerStats) UnsetOomKills()`

UnsetOomKills ensures that no value is present for OomKills, not even an explicit nil
### GetPageFaults

`func (o *ContainerStats) GetPageFaults() uint64`

GetPageFaults returns the PageFaults field if non-nil, zero value otherwise.

### GetPageFaultsOk

`func (o *ContainerStats) GetPageFaultsOk() (*uint64, bool)`

GetPageFaultsOk returns a tuple with the PageFaults field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPageFaults

`func (o *ContainerStats) SetPageFaults(v uint64)`

SetPageFaults sets PageFaults field to given value.


### SetPageFaultsNil

`func (o *ContainerStats) SetPageFaultsNil(b bool)`

 SetPageFaultsNil sets the value for PageFaults to be an explicit nil

### UnsetPageFaults
`func (o *ContainerStats) UnsetPageFaults()`

UnsetPageFaults ensures that no value is present for PageFaults, not even an explicit nil
### GetPageMajorFaults

`func (o *ContainerStats) GetPageMajorFaults() uint64`

GetPageMajorFaults returns the PageMajorFaults field if non-nil, zero value otherwise.

### GetPageMajorFaultsOk

`func (o *ContainerStats) GetPageMajorFaultsOk() (*uint64, bool)`

GetPageMajorFaultsOk returns a tuple with the PageMajorFaults field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPageMajorFaults

`func (o *ContainerStats) SetPageMajorFaults(v uint64)`

SetPageMajorFaults sets PageMajorFaults field to given value.


### SetPageMajorFaultsNil

`func (o *ContainerStats) SetPageMajorFaultsNil(b bool)`

 SetPageMajorFaultsNil sets the value for PageMajorFaults to be an explicit nil

### UnsetPageMajorFaults
`func (o *ContainerStats) UnsetPageMajorFaults()`

UnsetPageMajorFaults ensures that no value is present for PageMajorFaults, not even an explicit nil
### GetServiceName

`func (o *ContainerStats) GetServiceName() string`

GetServiceName returns the ServiceName field if non-nil, zero value otherwise.

### GetServiceNameOk

`func (o *ContainerStats) GetServiceNameOk() (*string, bool)`

GetServiceNameOk returns a tuple with the ServiceName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceName

`func (o *ContainerStats) SetServiceName(v string)`

SetServiceName sets ServiceName field to given value.


### GetStartedAt

`func (o *ContainerStats) GetStartedAt() time.Time`

GetStartedAt returns the StartedAt field if non-nil, zero value otherwise.

### GetStartedAtOk

`func (o *ContainerStats) GetStartedAtOk() (*time.Time, bool)`

GetStartedAtOk returns a tuple with the StartedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAt

`func (o *ContainerStats) SetStartedAt(v time.Time)`

SetStartedAt sets StartedAt field to given value.


### SetStartedAtNil

`func (o *ContainerStats) SetStartedAtNil(b bool)`

 SetStartedAtNil sets the value for StartedAt to be an explicit nil

### UnsetStartedAt
`func (o *ContainerStats) UnsetStartedAt()`

UnsetStartedAt ensures that no value is present for StartedAt, not even an explicit nil
### GetState

`func (o *ContainerStats) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *ContainerStats) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *ContainerStats) SetState(v string)`

SetState sets State field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


