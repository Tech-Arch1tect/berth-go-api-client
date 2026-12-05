# ServerOverview

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Ceiling** | **[]string** |  | 
**Stacks** | [**[]StackStatus**](StackStatus.md) |  | 

## Methods

### NewServerOverview

`func NewServerOverview(ceiling []string, stacks []StackStatus, ) *ServerOverview`

NewServerOverview instantiates a new ServerOverview object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServerOverviewWithDefaults

`func NewServerOverviewWithDefaults() *ServerOverview`

NewServerOverviewWithDefaults instantiates a new ServerOverview object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCeiling

`func (o *ServerOverview) GetCeiling() []string`

GetCeiling returns the Ceiling field if non-nil, zero value otherwise.

### GetCeilingOk

`func (o *ServerOverview) GetCeilingOk() (*[]string, bool)`

GetCeilingOk returns a tuple with the Ceiling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCeiling

`func (o *ServerOverview) SetCeiling(v []string)`

SetCeiling sets Ceiling field to given value.


### GetStacks

`func (o *ServerOverview) GetStacks() []StackStatus`

GetStacks returns the Stacks field if non-nil, zero value otherwise.

### GetStacksOk

`func (o *ServerOverview) GetStacksOk() (*[]StackStatus, bool)`

GetStacksOk returns a tuple with the Stacks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStacks

`func (o *ServerOverview) SetStacks(v []StackStatus)`

SetStacks sets Stacks field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


