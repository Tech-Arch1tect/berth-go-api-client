# ServerSection

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CollectedAt** | **time.Time** |  | 
**Servers** | [**[]ServerStatus**](ServerStatus.md) |  | 

## Methods

### NewServerSection

`func NewServerSection(collectedAt time.Time, servers []ServerStatus, ) *ServerSection`

NewServerSection instantiates a new ServerSection object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServerSectionWithDefaults

`func NewServerSectionWithDefaults() *ServerSection`

NewServerSectionWithDefaults instantiates a new ServerSection object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCollectedAt

`func (o *ServerSection) GetCollectedAt() time.Time`

GetCollectedAt returns the CollectedAt field if non-nil, zero value otherwise.

### GetCollectedAtOk

`func (o *ServerSection) GetCollectedAtOk() (*time.Time, bool)`

GetCollectedAtOk returns a tuple with the CollectedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCollectedAt

`func (o *ServerSection) SetCollectedAt(v time.Time)`

SetCollectedAt sets CollectedAt field to given value.


### GetServers

`func (o *ServerSection) GetServers() []ServerStatus`

GetServers returns the Servers field if non-nil, zero value otherwise.

### GetServersOk

`func (o *ServerSection) GetServersOk() (*[]ServerStatus, bool)`

GetServersOk returns a tuple with the Servers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServers

`func (o *ServerSection) SetServers(v []ServerStatus)`

SetServers sets Servers field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


