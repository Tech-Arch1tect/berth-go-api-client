# ServerStatus

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Stacks** | [**[]StackStatus2**](StackStatus2.md) |  | 
**State** | **string** |  | 

## Methods

### NewServerStatus

`func NewServerStatus(name string, stacks []StackStatus2, state string, ) *ServerStatus`

NewServerStatus instantiates a new ServerStatus object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServerStatusWithDefaults

`func NewServerStatusWithDefaults() *ServerStatus`

NewServerStatusWithDefaults instantiates a new ServerStatus object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *ServerStatus) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ServerStatus) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ServerStatus) SetName(v string)`

SetName sets Name field to given value.


### GetStacks

`func (o *ServerStatus) GetStacks() []StackStatus2`

GetStacks returns the Stacks field if non-nil, zero value otherwise.

### GetStacksOk

`func (o *ServerStatus) GetStacksOk() (*[]StackStatus2, bool)`

GetStacksOk returns a tuple with the Stacks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStacks

`func (o *ServerStatus) SetStacks(v []StackStatus2)`

SetStacks sets Stacks field to given value.


### GetState

`func (o *ServerStatus) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *ServerStatus) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *ServerStatus) SetState(v string)`

SetState sets State field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


