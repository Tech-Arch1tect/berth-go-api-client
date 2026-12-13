# \MonitoringAPI

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ApiV1AdminMonitoringTokensGet**](MonitoringAPI.md#ApiV1AdminMonitoringTokensGet) | **Get** /api/v1/admin/monitoring-tokens | List monitoring tokens
[**ApiV1AdminMonitoringTokensIdDelete**](MonitoringAPI.md#ApiV1AdminMonitoringTokensIdDelete) | **Delete** /api/v1/admin/monitoring-tokens/{id} | Revoke a monitoring token
[**ApiV1AdminMonitoringTokensPost**](MonitoringAPI.md#ApiV1AdminMonitoringTokensPost) | **Post** /api/v1/admin/monitoring-tokens | Create a monitoring token
[**ApiV1MonitoringGet**](MonitoringAPI.md#ApiV1MonitoringGet) | **Get** /api/v1/monitoring | Read the monitoring report



## ApiV1AdminMonitoringTokensGet

> ResponseTokenList ApiV1AdminMonitoringTokensGet(ctx).Execute()

List monitoring tokens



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
	resp, r, err := apiClient.MonitoringAPI.ApiV1AdminMonitoringTokensGet(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MonitoringAPI.ApiV1AdminMonitoringTokensGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1AdminMonitoringTokensGet`: ResponseTokenList
	fmt.Fprintf(os.Stdout, "Response from `MonitoringAPI.ApiV1AdminMonitoringTokensGet`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1AdminMonitoringTokensGetRequest struct via the builder pattern


### Return type

[**ResponseTokenList**](ResponseTokenList.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1AdminMonitoringTokensIdDelete

> ResponseRevokeResponse ApiV1AdminMonitoringTokensIdDelete(ctx, id).Execute()

Revoke a monitoring token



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
	id := int32(56) // int32 | Token ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MonitoringAPI.ApiV1AdminMonitoringTokensIdDelete(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MonitoringAPI.ApiV1AdminMonitoringTokensIdDelete``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1AdminMonitoringTokensIdDelete`: ResponseRevokeResponse
	fmt.Fprintf(os.Stdout, "Response from `MonitoringAPI.ApiV1AdminMonitoringTokensIdDelete`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Token ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1AdminMonitoringTokensIdDeleteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ResponseRevokeResponse**](ResponseRevokeResponse.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1AdminMonitoringTokensPost

> ResponseCreatedToken ApiV1AdminMonitoringTokensPost(ctx).CreateTokenRequest(createTokenRequest).Execute()

Create a monitoring token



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
	createTokenRequest := *openapiclient.NewCreateTokenRequest("Name_example") // CreateTokenRequest | Token name

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MonitoringAPI.ApiV1AdminMonitoringTokensPost(context.Background()).CreateTokenRequest(createTokenRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MonitoringAPI.ApiV1AdminMonitoringTokensPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1AdminMonitoringTokensPost`: ResponseCreatedToken
	fmt.Fprintf(os.Stdout, "Response from `MonitoringAPI.ApiV1AdminMonitoringTokensPost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1AdminMonitoringTokensPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createTokenRequest** | [**CreateTokenRequest**](CreateTokenRequest.md) | Token name | 

### Return type

[**ResponseCreatedToken**](ResponseCreatedToken.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1MonitoringGet

> ResponseReport ApiV1MonitoringGet(ctx).Execute()

Read the monitoring report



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
	resp, r, err := apiClient.MonitoringAPI.ApiV1MonitoringGet(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MonitoringAPI.ApiV1MonitoringGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1MonitoringGet`: ResponseReport
	fmt.Fprintf(os.Stdout, "Response from `MonitoringAPI.ApiV1MonitoringGet`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1MonitoringGetRequest struct via the builder pattern


### Return type

[**ResponseReport**](ResponseReport.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

