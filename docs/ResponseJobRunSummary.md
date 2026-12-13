# ResponseJobRunSummary

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Data** | [**JobRunSummary**](JobRunSummary.md) |  | 
**Error** | Pointer to [**NullableError**](Error.md) |  | [optional] 
**Meta** | Pointer to [**NullableMeta**](Meta.md) |  | [optional] 
**Success** | **bool** |  | 

## Methods

### NewResponseJobRunSummary

`func NewResponseJobRunSummary(data JobRunSummary, success bool, ) *ResponseJobRunSummary`

NewResponseJobRunSummary instantiates a new ResponseJobRunSummary object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewResponseJobRunSummaryWithDefaults

`func NewResponseJobRunSummaryWithDefaults() *ResponseJobRunSummary`

NewResponseJobRunSummaryWithDefaults instantiates a new ResponseJobRunSummary object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetData

`func (o *ResponseJobRunSummary) GetData() JobRunSummary`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *ResponseJobRunSummary) GetDataOk() (*JobRunSummary, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *ResponseJobRunSummary) SetData(v JobRunSummary)`

SetData sets Data field to given value.


### GetError

`func (o *ResponseJobRunSummary) GetError() Error`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *ResponseJobRunSummary) GetErrorOk() (*Error, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *ResponseJobRunSummary) SetError(v Error)`

SetError sets Error field to given value.

### HasError

`func (o *ResponseJobRunSummary) HasError() bool`

HasError returns a boolean if a field has been set.

### SetErrorNil

`func (o *ResponseJobRunSummary) SetErrorNil(b bool)`

 SetErrorNil sets the value for Error to be an explicit nil

### UnsetError
`func (o *ResponseJobRunSummary) UnsetError()`

UnsetError ensures that no value is present for Error, not even an explicit nil
### GetMeta

`func (o *ResponseJobRunSummary) GetMeta() Meta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *ResponseJobRunSummary) GetMetaOk() (*Meta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *ResponseJobRunSummary) SetMeta(v Meta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *ResponseJobRunSummary) HasMeta() bool`

HasMeta returns a boolean if a field has been set.

### SetMetaNil

`func (o *ResponseJobRunSummary) SetMetaNil(b bool)`

 SetMetaNil sets the value for Meta to be an explicit nil

### UnsetMeta
`func (o *ResponseJobRunSummary) UnsetMeta()`

UnsetMeta ensures that no value is present for Meta, not even an explicit nil
### GetSuccess

`func (o *ResponseJobRunSummary) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *ResponseJobRunSummary) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *ResponseJobRunSummary) SetSuccess(v bool)`

SetSuccess sets Success field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


