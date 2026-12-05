# Status

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Ceiling** | **[]string** |  | 
**Grants** | [**Grants**](Grants.md) |  | 
**LoadError** | Pointer to **string** |  | [optional] 
**Violations** | [**[]Violation**](Violation.md) |  | 

## Methods

### NewStatus

`func NewStatus(ceiling []string, grants Grants, violations []Violation, ) *Status`

NewStatus instantiates a new Status object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStatusWithDefaults

`func NewStatusWithDefaults() *Status`

NewStatusWithDefaults instantiates a new Status object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCeiling

`func (o *Status) GetCeiling() []string`

GetCeiling returns the Ceiling field if non-nil, zero value otherwise.

### GetCeilingOk

`func (o *Status) GetCeilingOk() (*[]string, bool)`

GetCeilingOk returns a tuple with the Ceiling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCeiling

`func (o *Status) SetCeiling(v []string)`

SetCeiling sets Ceiling field to given value.


### GetGrants

`func (o *Status) GetGrants() Grants`

GetGrants returns the Grants field if non-nil, zero value otherwise.

### GetGrantsOk

`func (o *Status) GetGrantsOk() (*Grants, bool)`

GetGrantsOk returns a tuple with the Grants field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGrants

`func (o *Status) SetGrants(v Grants)`

SetGrants sets Grants field to given value.


### GetLoadError

`func (o *Status) GetLoadError() string`

GetLoadError returns the LoadError field if non-nil, zero value otherwise.

### GetLoadErrorOk

`func (o *Status) GetLoadErrorOk() (*string, bool)`

GetLoadErrorOk returns a tuple with the LoadError field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLoadError

`func (o *Status) SetLoadError(v string)`

SetLoadError sets LoadError field to given value.

### HasLoadError

`func (o *Status) HasLoadError() bool`

HasLoadError returns a boolean if a field has been set.

### GetViolations

`func (o *Status) GetViolations() []Violation`

GetViolations returns the Violations field if non-nil, zero value otherwise.

### GetViolationsOk

`func (o *Status) GetViolationsOk() (*[]Violation, bool)`

GetViolationsOk returns a tuple with the Violations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetViolations

`func (o *Status) SetViolations(v []Violation)`

SetViolations sets Violations field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


