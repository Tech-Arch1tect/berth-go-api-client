# Grants

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Build** | **[]string** |  | 
**Capabilities** | **[]string** |  | 
**ContainerNames** | **[]string** |  | 
**Devices** | **[]string** |  | 
**DockerSocket** | **bool** |  | 
**ExternalLinks** | **[]string** |  | 
**HostNamespaces** | **[]string** |  | 
**HostPaths** | [**[]HostPathGrant**](HostPathGrant.md) |  | 
**Networks** | **[]string** |  | 
**Privileged** | **bool** |  | 
**Volumes** | **[]string** |  | 

## Methods

### NewGrants

`func NewGrants(build []string, capabilities []string, containerNames []string, devices []string, dockerSocket bool, externalLinks []string, hostNamespaces []string, hostPaths []HostPathGrant, networks []string, privileged bool, volumes []string, ) *Grants`

NewGrants instantiates a new Grants object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGrantsWithDefaults

`func NewGrantsWithDefaults() *Grants`

NewGrantsWithDefaults instantiates a new Grants object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBuild

`func (o *Grants) GetBuild() []string`

GetBuild returns the Build field if non-nil, zero value otherwise.

### GetBuildOk

`func (o *Grants) GetBuildOk() (*[]string, bool)`

GetBuildOk returns a tuple with the Build field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuild

`func (o *Grants) SetBuild(v []string)`

SetBuild sets Build field to given value.


### GetCapabilities

`func (o *Grants) GetCapabilities() []string`

GetCapabilities returns the Capabilities field if non-nil, zero value otherwise.

### GetCapabilitiesOk

`func (o *Grants) GetCapabilitiesOk() (*[]string, bool)`

GetCapabilitiesOk returns a tuple with the Capabilities field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCapabilities

`func (o *Grants) SetCapabilities(v []string)`

SetCapabilities sets Capabilities field to given value.


### GetContainerNames

`func (o *Grants) GetContainerNames() []string`

GetContainerNames returns the ContainerNames field if non-nil, zero value otherwise.

### GetContainerNamesOk

`func (o *Grants) GetContainerNamesOk() (*[]string, bool)`

GetContainerNamesOk returns a tuple with the ContainerNames field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContainerNames

`func (o *Grants) SetContainerNames(v []string)`

SetContainerNames sets ContainerNames field to given value.


### GetDevices

`func (o *Grants) GetDevices() []string`

GetDevices returns the Devices field if non-nil, zero value otherwise.

### GetDevicesOk

`func (o *Grants) GetDevicesOk() (*[]string, bool)`

GetDevicesOk returns a tuple with the Devices field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDevices

`func (o *Grants) SetDevices(v []string)`

SetDevices sets Devices field to given value.


### GetDockerSocket

`func (o *Grants) GetDockerSocket() bool`

GetDockerSocket returns the DockerSocket field if non-nil, zero value otherwise.

### GetDockerSocketOk

`func (o *Grants) GetDockerSocketOk() (*bool, bool)`

GetDockerSocketOk returns a tuple with the DockerSocket field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDockerSocket

`func (o *Grants) SetDockerSocket(v bool)`

SetDockerSocket sets DockerSocket field to given value.


### GetExternalLinks

`func (o *Grants) GetExternalLinks() []string`

GetExternalLinks returns the ExternalLinks field if non-nil, zero value otherwise.

### GetExternalLinksOk

`func (o *Grants) GetExternalLinksOk() (*[]string, bool)`

GetExternalLinksOk returns a tuple with the ExternalLinks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExternalLinks

`func (o *Grants) SetExternalLinks(v []string)`

SetExternalLinks sets ExternalLinks field to given value.


### GetHostNamespaces

`func (o *Grants) GetHostNamespaces() []string`

GetHostNamespaces returns the HostNamespaces field if non-nil, zero value otherwise.

### GetHostNamespacesOk

`func (o *Grants) GetHostNamespacesOk() (*[]string, bool)`

GetHostNamespacesOk returns a tuple with the HostNamespaces field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHostNamespaces

`func (o *Grants) SetHostNamespaces(v []string)`

SetHostNamespaces sets HostNamespaces field to given value.


### GetHostPaths

`func (o *Grants) GetHostPaths() []HostPathGrant`

GetHostPaths returns the HostPaths field if non-nil, zero value otherwise.

### GetHostPathsOk

`func (o *Grants) GetHostPathsOk() (*[]HostPathGrant, bool)`

GetHostPathsOk returns a tuple with the HostPaths field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHostPaths

`func (o *Grants) SetHostPaths(v []HostPathGrant)`

SetHostPaths sets HostPaths field to given value.


### GetNetworks

`func (o *Grants) GetNetworks() []string`

GetNetworks returns the Networks field if non-nil, zero value otherwise.

### GetNetworksOk

`func (o *Grants) GetNetworksOk() (*[]string, bool)`

GetNetworksOk returns a tuple with the Networks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworks

`func (o *Grants) SetNetworks(v []string)`

SetNetworks sets Networks field to given value.


### GetPrivileged

`func (o *Grants) GetPrivileged() bool`

GetPrivileged returns the Privileged field if non-nil, zero value otherwise.

### GetPrivilegedOk

`func (o *Grants) GetPrivilegedOk() (*bool, bool)`

GetPrivilegedOk returns a tuple with the Privileged field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrivileged

`func (o *Grants) SetPrivileged(v bool)`

SetPrivileged sets Privileged field to given value.


### GetVolumes

`func (o *Grants) GetVolumes() []string`

GetVolumes returns the Volumes field if non-nil, zero value otherwise.

### GetVolumesOk

`func (o *Grants) GetVolumesOk() (*[]string, bool)`

GetVolumesOk returns a tuple with the Volumes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVolumes

`func (o *Grants) SetVolumes(v []string)`

SetVolumes sets Volumes field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


