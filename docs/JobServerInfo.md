# JobServerInfo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Deleted** | **bool** |  | 
**ServerId** | **int32** |  | 
**ServerName** | **string** |  | 

## Methods

### NewJobServerInfo

`func NewJobServerInfo(deleted bool, serverId int32, serverName string, ) *JobServerInfo`

NewJobServerInfo instantiates a new JobServerInfo object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewJobServerInfoWithDefaults

`func NewJobServerInfoWithDefaults() *JobServerInfo`

NewJobServerInfoWithDefaults instantiates a new JobServerInfo object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDeleted

`func (o *JobServerInfo) GetDeleted() bool`

GetDeleted returns the Deleted field if non-nil, zero value otherwise.

### GetDeletedOk

`func (o *JobServerInfo) GetDeletedOk() (*bool, bool)`

GetDeletedOk returns a tuple with the Deleted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeleted

`func (o *JobServerInfo) SetDeleted(v bool)`

SetDeleted sets Deleted field to given value.


### GetServerId

`func (o *JobServerInfo) GetServerId() int32`

GetServerId returns the ServerId field if non-nil, zero value otherwise.

### GetServerIdOk

`func (o *JobServerInfo) GetServerIdOk() (*int32, bool)`

GetServerIdOk returns a tuple with the ServerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerId

`func (o *JobServerInfo) SetServerId(v int32)`

SetServerId sets ServerId field to given value.


### GetServerName

`func (o *JobServerInfo) GetServerName() string`

GetServerName returns the ServerName field if non-nil, zero value otherwise.

### GetServerNameOk

`func (o *JobServerInfo) GetServerNameOk() (*string, bool)`

GetServerNameOk returns a tuple with the ServerName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerName

`func (o *JobServerInfo) SetServerName(v string)`

SetServerName sets ServerName field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


