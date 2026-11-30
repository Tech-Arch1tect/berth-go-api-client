# \ApiKeysAPI

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ApiV1ApiKeysGet**](ApiKeysAPI.md#ApiV1ApiKeysGet) | **Get** /api/v1/api-keys | List API keys
[**ApiV1ApiKeysGrantablePermissionsGet**](ApiKeysAPI.md#ApiV1ApiKeysGrantablePermissionsGet) | **Get** /api/v1/api-keys/grantable-permissions | List permissions the caller can grant to API keys
[**ApiV1ApiKeysIdDelete**](ApiKeysAPI.md#ApiV1ApiKeysIdDelete) | **Delete** /api/v1/api-keys/{id} | Revoke API key
[**ApiV1ApiKeysIdGet**](ApiKeysAPI.md#ApiV1ApiKeysIdGet) | **Get** /api/v1/api-keys/{id} | Get API key
[**ApiV1ApiKeysIdScopesGet**](ApiKeysAPI.md#ApiV1ApiKeysIdScopesGet) | **Get** /api/v1/api-keys/{id}/scopes | List API key scopes
[**ApiV1ApiKeysIdScopesPost**](ApiKeysAPI.md#ApiV1ApiKeysIdScopesPost) | **Post** /api/v1/api-keys/{id}/scopes | Add scope to API key
[**ApiV1ApiKeysIdScopesPut**](ApiKeysAPI.md#ApiV1ApiKeysIdScopesPut) | **Put** /api/v1/api-keys/{id}/scopes | Replace API key scopes
[**ApiV1ApiKeysIdScopesScopeIdDelete**](ApiKeysAPI.md#ApiV1ApiKeysIdScopesScopeIdDelete) | **Delete** /api/v1/api-keys/{id}/scopes/{scopeId} | Remove scope from API key
[**ApiV1ApiKeysPost**](ApiKeysAPI.md#ApiV1ApiKeysPost) | **Post** /api/v1/api-keys | Create API key



## ApiV1ApiKeysGet

> ResponseAPIKeyInfo ApiV1ApiKeysGet(ctx).Execute()

List API keys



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

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ApiKeysAPI.ApiV1ApiKeysGet(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ApiKeysAPI.ApiV1ApiKeysGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ApiKeysGet`: ResponseAPIKeyInfo
	fmt.Fprintf(os.Stdout, "Response from `ApiKeysAPI.ApiV1ApiKeysGet`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ApiKeysGetRequest struct via the builder pattern


### Return type

[**ResponseAPIKeyInfo**](ResponseAPIKeyInfo.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ApiKeysGrantablePermissionsGet

> ResponseGrantablePermissionsData ApiV1ApiKeysGrantablePermissionsGet(ctx).Execute()

List permissions the caller can grant to API keys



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

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ApiKeysAPI.ApiV1ApiKeysGrantablePermissionsGet(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ApiKeysAPI.ApiV1ApiKeysGrantablePermissionsGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ApiKeysGrantablePermissionsGet`: ResponseGrantablePermissionsData
	fmt.Fprintf(os.Stdout, "Response from `ApiKeysAPI.ApiV1ApiKeysGrantablePermissionsGet`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ApiKeysGrantablePermissionsGetRequest struct via the builder pattern


### Return type

[**ResponseGrantablePermissionsData**](ResponseGrantablePermissionsData.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ApiKeysIdDelete

> ResponseMessageData3 ApiV1ApiKeysIdDelete(ctx, id).Execute()

Revoke API key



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
	id := int32(56) // int32 | API key ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ApiKeysAPI.ApiV1ApiKeysIdDelete(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ApiKeysAPI.ApiV1ApiKeysIdDelete``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ApiKeysIdDelete`: ResponseMessageData3
	fmt.Fprintf(os.Stdout, "Response from `ApiKeysAPI.ApiV1ApiKeysIdDelete`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | API key ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ApiKeysIdDeleteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ResponseMessageData3**](ResponseMessageData3.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ApiKeysIdGet

> ResponseAPIKeyInfo2 ApiV1ApiKeysIdGet(ctx, id).Execute()

Get API key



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
	id := int32(56) // int32 | API key ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ApiKeysAPI.ApiV1ApiKeysIdGet(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ApiKeysAPI.ApiV1ApiKeysIdGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ApiKeysIdGet`: ResponseAPIKeyInfo2
	fmt.Fprintf(os.Stdout, "Response from `ApiKeysAPI.ApiV1ApiKeysIdGet`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | API key ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ApiKeysIdGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ResponseAPIKeyInfo2**](ResponseAPIKeyInfo2.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ApiKeysIdScopesGet

> ResponseAPIKeyScopeInfo ApiV1ApiKeysIdScopesGet(ctx, id).Execute()

List API key scopes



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
	id := int32(56) // int32 | API key ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ApiKeysAPI.ApiV1ApiKeysIdScopesGet(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ApiKeysAPI.ApiV1ApiKeysIdScopesGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ApiKeysIdScopesGet`: ResponseAPIKeyScopeInfo
	fmt.Fprintf(os.Stdout, "Response from `ApiKeysAPI.ApiV1ApiKeysIdScopesGet`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | API key ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ApiKeysIdScopesGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ResponseAPIKeyScopeInfo**](ResponseAPIKeyScopeInfo.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ApiKeysIdScopesPost

> ResponseMessageData3 ApiV1ApiKeysIdScopesPost(ctx, id).AddScopeRequest(addScopeRequest).Execute()

Add scope to API key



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
	id := int32(56) // int32 | API key ID
	addScopeRequest := *openapiclient.NewAddScopeRequest("Permission_example", "StackPattern_example") // AddScopeRequest | Scope details

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ApiKeysAPI.ApiV1ApiKeysIdScopesPost(context.Background(), id).AddScopeRequest(addScopeRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ApiKeysAPI.ApiV1ApiKeysIdScopesPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ApiKeysIdScopesPost`: ResponseMessageData3
	fmt.Fprintf(os.Stdout, "Response from `ApiKeysAPI.ApiV1ApiKeysIdScopesPost`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | API key ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ApiKeysIdScopesPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **addScopeRequest** | [**AddScopeRequest**](AddScopeRequest.md) | Scope details | 

### Return type

[**ResponseMessageData3**](ResponseMessageData3.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ApiKeysIdScopesPut

> ResponseAPIKeyScopeInfo ApiV1ApiKeysIdScopesPut(ctx, id).ReplaceScopesRequest(replaceScopesRequest).Execute()

Replace API key scopes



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
	id := int32(56) // int32 | API key ID
	replaceScopesRequest := *openapiclient.NewReplaceScopesRequest([]openapiclient.AddScopeRequest{*openapiclient.NewAddScopeRequest("Permission_example", "StackPattern_example")}) // ReplaceScopesRequest | The complete desired scope list

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ApiKeysAPI.ApiV1ApiKeysIdScopesPut(context.Background(), id).ReplaceScopesRequest(replaceScopesRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ApiKeysAPI.ApiV1ApiKeysIdScopesPut``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ApiKeysIdScopesPut`: ResponseAPIKeyScopeInfo
	fmt.Fprintf(os.Stdout, "Response from `ApiKeysAPI.ApiV1ApiKeysIdScopesPut`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | API key ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ApiKeysIdScopesPutRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **replaceScopesRequest** | [**ReplaceScopesRequest**](ReplaceScopesRequest.md) | The complete desired scope list | 

### Return type

[**ResponseAPIKeyScopeInfo**](ResponseAPIKeyScopeInfo.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ApiKeysIdScopesScopeIdDelete

> ResponseMessageData3 ApiV1ApiKeysIdScopesScopeIdDelete(ctx, id, scopeId).Execute()

Remove scope from API key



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
	id := int32(56) // int32 | API key ID
	scopeId := int32(56) // int32 | Scope ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ApiKeysAPI.ApiV1ApiKeysIdScopesScopeIdDelete(context.Background(), id, scopeId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ApiKeysAPI.ApiV1ApiKeysIdScopesScopeIdDelete``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ApiKeysIdScopesScopeIdDelete`: ResponseMessageData3
	fmt.Fprintf(os.Stdout, "Response from `ApiKeysAPI.ApiV1ApiKeysIdScopesScopeIdDelete`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | API key ID | 
**scopeId** | **int32** | Scope ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ApiKeysIdScopesScopeIdDeleteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**ResponseMessageData3**](ResponseMessageData3.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ApiKeysPost

> ResponseCreateAPIKeyData ApiV1ApiKeysPost(ctx).CreateAPIKeyRequest(createAPIKeyRequest).Execute()

Create API key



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
	createAPIKeyRequest := *openapiclient.NewCreateAPIKeyRequest("Name_example") // CreateAPIKeyRequest | API key creation request

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ApiKeysAPI.ApiV1ApiKeysPost(context.Background()).CreateAPIKeyRequest(createAPIKeyRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ApiKeysAPI.ApiV1ApiKeysPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ApiKeysPost`: ResponseCreateAPIKeyData
	fmt.Fprintf(os.Stdout, "Response from `ApiKeysAPI.ApiV1ApiKeysPost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ApiKeysPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAPIKeyRequest** | [**CreateAPIKeyRequest**](CreateAPIKeyRequest.md) | API key creation request | 

### Return type

[**ResponseCreateAPIKeyData**](ResponseCreateAPIKeyData.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

