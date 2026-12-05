# Violation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Grant** | Pointer to **string** |  | [optional] 
**Key** | **string** |  | 
**Reason** | Pointer to **string** |  | [optional] 
**Service** | Pointer to **string** |  | [optional] 
**Value** | **string** |  | 

## Methods

### NewViolation

`func NewViolation(key string, value string, ) *Violation`

NewViolation instantiates a new Violation object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewViolationWithDefaults

`func NewViolationWithDefaults() *Violation`

NewViolationWithDefaults instantiates a new Violation object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetGrant

`func (o *Violation) GetGrant() string`

GetGrant returns the Grant field if non-nil, zero value otherwise.

### GetGrantOk

`func (o *Violation) GetGrantOk() (*string, bool)`

GetGrantOk returns a tuple with the Grant field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGrant

`func (o *Violation) SetGrant(v string)`

SetGrant sets Grant field to given value.

### HasGrant

`func (o *Violation) HasGrant() bool`

HasGrant returns a boolean if a field has been set.

### GetKey

`func (o *Violation) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *Violation) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *Violation) SetKey(v string)`

SetKey sets Key field to given value.


### GetReason

`func (o *Violation) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *Violation) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *Violation) SetReason(v string)`

SetReason sets Reason field to given value.

### HasReason

`func (o *Violation) HasReason() bool`

HasReason returns a boolean if a field has been set.

### GetService

`func (o *Violation) GetService() string`

GetService returns the Service field if non-nil, zero value otherwise.

### GetServiceOk

`func (o *Violation) GetServiceOk() (*string, bool)`

GetServiceOk returns a tuple with the Service field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetService

`func (o *Violation) SetService(v string)`

SetService sets Service field to given value.

### HasService

`func (o *Violation) HasService() bool`

HasService returns a boolean if a field has been set.

### GetValue

`func (o *Violation) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *Violation) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *Violation) SetValue(v string)`

SetValue sets Value field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


