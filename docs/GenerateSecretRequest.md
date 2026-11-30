# GenerateSecretRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Digits** | Pointer to **NullableBool** |  | [optional] 
**ExcludeAmbiguous** | Pointer to **NullableBool** |  | [optional] 
**Length** | Pointer to **NullableInt32** |  | [optional] 
**Lowercase** | Pointer to **NullableBool** |  | [optional] 
**Symbols** | Pointer to **NullableBool** |  | [optional] 
**Uppercase** | Pointer to **NullableBool** |  | [optional] 

## Methods

### NewGenerateSecretRequest

`func NewGenerateSecretRequest() *GenerateSecretRequest`

NewGenerateSecretRequest instantiates a new GenerateSecretRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGenerateSecretRequestWithDefaults

`func NewGenerateSecretRequestWithDefaults() *GenerateSecretRequest`

NewGenerateSecretRequestWithDefaults instantiates a new GenerateSecretRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDigits

`func (o *GenerateSecretRequest) GetDigits() bool`

GetDigits returns the Digits field if non-nil, zero value otherwise.

### GetDigitsOk

`func (o *GenerateSecretRequest) GetDigitsOk() (*bool, bool)`

GetDigitsOk returns a tuple with the Digits field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDigits

`func (o *GenerateSecretRequest) SetDigits(v bool)`

SetDigits sets Digits field to given value.

### HasDigits

`func (o *GenerateSecretRequest) HasDigits() bool`

HasDigits returns a boolean if a field has been set.

### SetDigitsNil

`func (o *GenerateSecretRequest) SetDigitsNil(b bool)`

 SetDigitsNil sets the value for Digits to be an explicit nil

### UnsetDigits
`func (o *GenerateSecretRequest) UnsetDigits()`

UnsetDigits ensures that no value is present for Digits, not even an explicit nil
### GetExcludeAmbiguous

`func (o *GenerateSecretRequest) GetExcludeAmbiguous() bool`

GetExcludeAmbiguous returns the ExcludeAmbiguous field if non-nil, zero value otherwise.

### GetExcludeAmbiguousOk

`func (o *GenerateSecretRequest) GetExcludeAmbiguousOk() (*bool, bool)`

GetExcludeAmbiguousOk returns a tuple with the ExcludeAmbiguous field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExcludeAmbiguous

`func (o *GenerateSecretRequest) SetExcludeAmbiguous(v bool)`

SetExcludeAmbiguous sets ExcludeAmbiguous field to given value.

### HasExcludeAmbiguous

`func (o *GenerateSecretRequest) HasExcludeAmbiguous() bool`

HasExcludeAmbiguous returns a boolean if a field has been set.

### SetExcludeAmbiguousNil

`func (o *GenerateSecretRequest) SetExcludeAmbiguousNil(b bool)`

 SetExcludeAmbiguousNil sets the value for ExcludeAmbiguous to be an explicit nil

### UnsetExcludeAmbiguous
`func (o *GenerateSecretRequest) UnsetExcludeAmbiguous()`

UnsetExcludeAmbiguous ensures that no value is present for ExcludeAmbiguous, not even an explicit nil
### GetLength

`func (o *GenerateSecretRequest) GetLength() int32`

GetLength returns the Length field if non-nil, zero value otherwise.

### GetLengthOk

`func (o *GenerateSecretRequest) GetLengthOk() (*int32, bool)`

GetLengthOk returns a tuple with the Length field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLength

`func (o *GenerateSecretRequest) SetLength(v int32)`

SetLength sets Length field to given value.

### HasLength

`func (o *GenerateSecretRequest) HasLength() bool`

HasLength returns a boolean if a field has been set.

### SetLengthNil

`func (o *GenerateSecretRequest) SetLengthNil(b bool)`

 SetLengthNil sets the value for Length to be an explicit nil

### UnsetLength
`func (o *GenerateSecretRequest) UnsetLength()`

UnsetLength ensures that no value is present for Length, not even an explicit nil
### GetLowercase

`func (o *GenerateSecretRequest) GetLowercase() bool`

GetLowercase returns the Lowercase field if non-nil, zero value otherwise.

### GetLowercaseOk

`func (o *GenerateSecretRequest) GetLowercaseOk() (*bool, bool)`

GetLowercaseOk returns a tuple with the Lowercase field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLowercase

`func (o *GenerateSecretRequest) SetLowercase(v bool)`

SetLowercase sets Lowercase field to given value.

### HasLowercase

`func (o *GenerateSecretRequest) HasLowercase() bool`

HasLowercase returns a boolean if a field has been set.

### SetLowercaseNil

`func (o *GenerateSecretRequest) SetLowercaseNil(b bool)`

 SetLowercaseNil sets the value for Lowercase to be an explicit nil

### UnsetLowercase
`func (o *GenerateSecretRequest) UnsetLowercase()`

UnsetLowercase ensures that no value is present for Lowercase, not even an explicit nil
### GetSymbols

`func (o *GenerateSecretRequest) GetSymbols() bool`

GetSymbols returns the Symbols field if non-nil, zero value otherwise.

### GetSymbolsOk

`func (o *GenerateSecretRequest) GetSymbolsOk() (*bool, bool)`

GetSymbolsOk returns a tuple with the Symbols field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSymbols

`func (o *GenerateSecretRequest) SetSymbols(v bool)`

SetSymbols sets Symbols field to given value.

### HasSymbols

`func (o *GenerateSecretRequest) HasSymbols() bool`

HasSymbols returns a boolean if a field has been set.

### SetSymbolsNil

`func (o *GenerateSecretRequest) SetSymbolsNil(b bool)`

 SetSymbolsNil sets the value for Symbols to be an explicit nil

### UnsetSymbols
`func (o *GenerateSecretRequest) UnsetSymbols()`

UnsetSymbols ensures that no value is present for Symbols, not even an explicit nil
### GetUppercase

`func (o *GenerateSecretRequest) GetUppercase() bool`

GetUppercase returns the Uppercase field if non-nil, zero value otherwise.

### GetUppercaseOk

`func (o *GenerateSecretRequest) GetUppercaseOk() (*bool, bool)`

GetUppercaseOk returns a tuple with the Uppercase field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUppercase

`func (o *GenerateSecretRequest) SetUppercase(v bool)`

SetUppercase sets Uppercase field to given value.

### HasUppercase

`func (o *GenerateSecretRequest) HasUppercase() bool`

HasUppercase returns a boolean if a field has been set.

### SetUppercaseNil

`func (o *GenerateSecretRequest) SetUppercaseNil(b bool)`

 SetUppercaseNil sets the value for Uppercase to be an explicit nil

### UnsetUppercase
`func (o *GenerateSecretRequest) UnsetUppercase()`

UnsetUppercase ensures that no value is present for Uppercase, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


