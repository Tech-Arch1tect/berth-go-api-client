# \SecretsAPI

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ApiV1ServersServeridStacksStacknameSecretsGet**](SecretsAPI.md#ApiV1ServersServeridStacksStacknameSecretsGet) | **Get** /api/v1/servers/{serverid}/stacks/{stackname}/secrets | List stack secrets
[**ApiV1ServersServeridStacksStacknameSecretsNameDelete**](SecretsAPI.md#ApiV1ServersServeridStacksStacknameSecretsNameDelete) | **Delete** /api/v1/servers/{serverid}/stacks/{stackname}/secrets/{name} | Delete a stack secret
[**ApiV1ServersServeridStacksStacknameSecretsNameGeneratePost**](SecretsAPI.md#ApiV1ServersServeridStacksStacknameSecretsNameGeneratePost) | **Post** /api/v1/servers/{serverid}/stacks/{stackname}/secrets/{name}/generate | Generate a stack secret
[**ApiV1ServersServeridStacksStacknameSecretsNamePut**](SecretsAPI.md#ApiV1ServersServeridStacksStacknameSecretsNamePut) | **Put** /api/v1/servers/{serverid}/stacks/{stackname}/secrets/{name} | Set a stack secret



## ApiV1ServersServeridStacksStacknameSecretsGet

> ResponseListSecretsData ApiV1ServersServeridStacksStacknameSecretsGet(ctx, serverid, stackname).Execute()

List stack secrets



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/tech-arch1tect/berth-go-api-client"
)

func main() {
	serverid := int32(56) // int32 | Server ID
	stackname := "stackname_example" // string | Stack name

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SecretsAPI.ApiV1ServersServeridStacksStacknameSecretsGet(context.Background(), serverid, stackname).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SecretsAPI.ApiV1ServersServeridStacksStacknameSecretsGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ServersServeridStacksStacknameSecretsGet`: ResponseListSecretsData
	fmt.Fprintf(os.Stdout, "Response from `SecretsAPI.ApiV1ServersServeridStacksStacknameSecretsGet`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverid** | **int32** | Server ID | 
**stackname** | **string** | Stack name | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ServersServeridStacksStacknameSecretsGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**ResponseListSecretsData**](ResponseListSecretsData.md)

### Authorization

[apiKey](../README.md#apiKey), [session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ServersServeridStacksStacknameSecretsNameDelete

> ApiV1ServersServeridStacksStacknameSecretsNameDelete(ctx, serverid, stackname, name).Execute()

Delete a stack secret



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/tech-arch1tect/berth-go-api-client"
)

func main() {
	serverid := int32(56) // int32 | Server ID
	stackname := "stackname_example" // string | Stack name
	name := "name_example" // string | Secret name

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.SecretsAPI.ApiV1ServersServeridStacksStacknameSecretsNameDelete(context.Background(), serverid, stackname, name).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SecretsAPI.ApiV1ServersServeridStacksStacknameSecretsNameDelete``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverid** | **int32** | Server ID | 
**stackname** | **string** | Stack name | 
**name** | **string** | Secret name | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ServersServeridStacksStacknameSecretsNameDeleteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------




### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey), [session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ServersServeridStacksStacknameSecretsNameGeneratePost

> ApiV1ServersServeridStacksStacknameSecretsNameGeneratePost(ctx, serverid, stackname, name).GenerateSecretRequest(generateSecretRequest).Execute()

Generate a stack secret



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/tech-arch1tect/berth-go-api-client"
)

func main() {
	serverid := int32(56) // int32 | Server ID
	stackname := "stackname_example" // string | Stack name
	name := "name_example" // string | Secret name
	generateSecretRequest := *openapiclient.NewGenerateSecretRequest() // GenerateSecretRequest | Generation settings

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.SecretsAPI.ApiV1ServersServeridStacksStacknameSecretsNameGeneratePost(context.Background(), serverid, stackname, name).GenerateSecretRequest(generateSecretRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SecretsAPI.ApiV1ServersServeridStacksStacknameSecretsNameGeneratePost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverid** | **int32** | Server ID | 
**stackname** | **string** | Stack name | 
**name** | **string** | Secret name | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ServersServeridStacksStacknameSecretsNameGeneratePostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



 **generateSecretRequest** | [**GenerateSecretRequest**](GenerateSecretRequest.md) | Generation settings | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey), [session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ServersServeridStacksStacknameSecretsNamePut

> ApiV1ServersServeridStacksStacknameSecretsNamePut(ctx, serverid, stackname, name).SetSecretRequest(setSecretRequest).Execute()

Set a stack secret



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/tech-arch1tect/berth-go-api-client"
)

func main() {
	serverid := int32(56) // int32 | Server ID
	stackname := "stackname_example" // string | Stack name
	name := "name_example" // string | Secret name: letters, digits, dots, dashes and underscores, not starting with a dot
	setSecretRequest := *openapiclient.NewSetSecretRequest("Value_example") // SetSecretRequest | The secret value

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.SecretsAPI.ApiV1ServersServeridStacksStacknameSecretsNamePut(context.Background(), serverid, stackname, name).SetSecretRequest(setSecretRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SecretsAPI.ApiV1ServersServeridStacksStacknameSecretsNamePut``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverid** | **int32** | Server ID | 
**stackname** | **string** | Stack name | 
**name** | **string** | Secret name: letters, digits, dots, dashes and underscores, not starting with a dot | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ServersServeridStacksStacknameSecretsNamePutRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



 **setSecretRequest** | [**SetSecretRequest**](SetSecretRequest.md) | The secret value | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey), [session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

