# GrantablePermissionsData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AllServers** | **[]string** |  | 
**Permissions** | [**[]GrantablePermission**](GrantablePermission.md) |  | 
**Servers** | [**[]GrantableServer**](GrantableServer.md) |  | 

## Methods

### NewGrantablePermissionsData

`func NewGrantablePermissionsData(allServers []string, permissions []GrantablePermission, servers []GrantableServer, ) *GrantablePermissionsData`

NewGrantablePermissionsData instantiates a new GrantablePermissionsData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGrantablePermissionsDataWithDefaults

`func NewGrantablePermissionsDataWithDefaults() *GrantablePermissionsData`

NewGrantablePermissionsDataWithDefaults instantiates a new GrantablePermissionsData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAllServers

`func (o *GrantablePermissionsData) GetAllServers() []string`

GetAllServers returns the AllServers field if non-nil, zero value otherwise.

### GetAllServersOk

`func (o *GrantablePermissionsData) GetAllServersOk() (*[]string, bool)`

GetAllServersOk returns a tuple with the AllServers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllServers

`func (o *GrantablePermissionsData) SetAllServers(v []string)`

SetAllServers sets AllServers field to given value.


### GetPermissions

`func (o *GrantablePermissionsData) GetPermissions() []GrantablePermission`

GetPermissions returns the Permissions field if non-nil, zero value otherwise.

### GetPermissionsOk

`func (o *GrantablePermissionsData) GetPermissionsOk() (*[]GrantablePermission, bool)`

GetPermissionsOk returns a tuple with the Permissions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPermissions

`func (o *GrantablePermissionsData) SetPermissions(v []GrantablePermission)`

SetPermissions sets Permissions field to given value.


### GetServers

`func (o *GrantablePermissionsData) GetServers() []GrantableServer`

GetServers returns the Servers field if non-nil, zero value otherwise.

### GetServersOk

`func (o *GrantablePermissionsData) GetServersOk() (*[]GrantableServer, bool)`

GetServersOk returns a tuple with the Servers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServers

`func (o *GrantablePermissionsData) SetServers(v []GrantableServer)`

SetServers sets Servers field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


