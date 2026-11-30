# GrantableServer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Permissions** | **[]string** |  | 
**ServerId** | **int32** |  | 
**ServerName** | **string** |  | 

## Methods

### NewGrantableServer

`func NewGrantableServer(permissions []string, serverId int32, serverName string, ) *GrantableServer`

NewGrantableServer instantiates a new GrantableServer object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGrantableServerWithDefaults

`func NewGrantableServerWithDefaults() *GrantableServer`

NewGrantableServerWithDefaults instantiates a new GrantableServer object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPermissions

`func (o *GrantableServer) GetPermissions() []string`

GetPermissions returns the Permissions field if non-nil, zero value otherwise.

### GetPermissionsOk

`func (o *GrantableServer) GetPermissionsOk() (*[]string, bool)`

GetPermissionsOk returns a tuple with the Permissions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPermissions

`func (o *GrantableServer) SetPermissions(v []string)`

SetPermissions sets Permissions field to given value.


### GetServerId

`func (o *GrantableServer) GetServerId() int32`

GetServerId returns the ServerId field if non-nil, zero value otherwise.

### GetServerIdOk

`func (o *GrantableServer) GetServerIdOk() (*int32, bool)`

GetServerIdOk returns a tuple with the ServerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerId

`func (o *GrantableServer) SetServerId(v int32)`

SetServerId sets ServerId field to given value.


### GetServerName

`func (o *GrantableServer) GetServerName() string`

GetServerName returns the ServerName field if non-nil, zero value otherwise.

### GetServerNameOk

`func (o *GrantableServer) GetServerNameOk() (*string, bool)`

GetServerNameOk returns a tuple with the ServerName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerName

`func (o *GrantableServer) SetServerName(v string)`

SetServerName sets ServerName field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


