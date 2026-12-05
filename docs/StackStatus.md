# StackStatus

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Ceiling** | **[]string** |  | 
**Grants** | [**Grants**](Grants.md) |  | 
**LoadError** | Pointer to **string** |  | [optional] 
**Name** | **string** |  | 
**Violations** | [**[]Violation**](Violation.md) |  | 

## Methods

### NewStackStatus

`func NewStackStatus(ceiling []string, grants Grants, name string, violations []Violation, ) *StackStatus`

NewStackStatus instantiates a new StackStatus object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStackStatusWithDefaults

`func NewStackStatusWithDefaults() *StackStatus`

NewStackStatusWithDefaults instantiates a new StackStatus object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCeiling

`func (o *StackStatus) GetCeiling() []string`

GetCeiling returns the Ceiling field if non-nil, zero value otherwise.

### GetCeilingOk

`func (o *StackStatus) GetCeilingOk() (*[]string, bool)`

GetCeilingOk returns a tuple with the Ceiling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCeiling

`func (o *StackStatus) SetCeiling(v []string)`

SetCeiling sets Ceiling field to given value.


### GetGrants

`func (o *StackStatus) GetGrants() Grants`

GetGrants returns the Grants field if non-nil, zero value otherwise.

### GetGrantsOk

`func (o *StackStatus) GetGrantsOk() (*Grants, bool)`

GetGrantsOk returns a tuple with the Grants field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGrants

`func (o *StackStatus) SetGrants(v Grants)`

SetGrants sets Grants field to given value.


### GetLoadError

`func (o *StackStatus) GetLoadError() string`

GetLoadError returns the LoadError field if non-nil, zero value otherwise.

### GetLoadErrorOk

`func (o *StackStatus) GetLoadErrorOk() (*string, bool)`

GetLoadErrorOk returns a tuple with the LoadError field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLoadError

`func (o *StackStatus) SetLoadError(v string)`

SetLoadError sets LoadError field to given value.

### HasLoadError

`func (o *StackStatus) HasLoadError() bool`

HasLoadError returns a boolean if a field has been set.

### GetName

`func (o *StackStatus) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *StackStatus) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *StackStatus) SetName(v string)`

SetName sets Name field to given value.


### GetViolations

`func (o *StackStatus) GetViolations() []Violation`

GetViolations returns the Violations field if non-nil, zero value otherwise.

### GetViolationsOk

`func (o *StackStatus) GetViolationsOk() (*[]Violation, bool)`

GetViolationsOk returns a tuple with the Violations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetViolations

`func (o *StackStatus) SetViolations(v []Violation)`

SetViolations sets Violations field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


