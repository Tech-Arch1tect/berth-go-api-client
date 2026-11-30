# GrantablePermission

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | **string** |  | 
**IsApiKeyOnly** | **bool** |  | 
**Name** | **string** |  | 

## Methods

### NewGrantablePermission

`func NewGrantablePermission(description string, isApiKeyOnly bool, name string, ) *GrantablePermission`

NewGrantablePermission instantiates a new GrantablePermission object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGrantablePermissionWithDefaults

`func NewGrantablePermissionWithDefaults() *GrantablePermission`

NewGrantablePermissionWithDefaults instantiates a new GrantablePermission object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDescription

`func (o *GrantablePermission) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *GrantablePermission) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *GrantablePermission) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetIsApiKeyOnly

`func (o *GrantablePermission) GetIsApiKeyOnly() bool`

GetIsApiKeyOnly returns the IsApiKeyOnly field if non-nil, zero value otherwise.

### GetIsApiKeyOnlyOk

`func (o *GrantablePermission) GetIsApiKeyOnlyOk() (*bool, bool)`

GetIsApiKeyOnlyOk returns a tuple with the IsApiKeyOnly field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsApiKeyOnly

`func (o *GrantablePermission) SetIsApiKeyOnly(v bool)`

SetIsApiKeyOnly sets IsApiKeyOnly field to given value.


### GetName

`func (o *GrantablePermission) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *GrantablePermission) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *GrantablePermission) SetName(v string)`

SetName sets Name field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


