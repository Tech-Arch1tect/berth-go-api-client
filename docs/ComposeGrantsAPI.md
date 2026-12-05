# \ComposeGrantsAPI

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ApiV1AdminServersServeridComposeGrantsGet**](ComposeGrantsAPI.md#ApiV1AdminServersServeridComposeGrantsGet) | **Get** /api/v1/admin/servers/{serverid}/compose-grants | List compose grants of a server&#39;s stacks
[**ApiV1AdminServersServeridStacksStacknameComposeGrantsGet**](ComposeGrantsAPI.md#ApiV1AdminServersServeridStacksStacknameComposeGrantsGet) | **Get** /api/v1/admin/servers/{serverid}/stacks/{stackname}/compose-grants | Get a stack&#39;s compose grants
[**ApiV1AdminServersServeridStacksStacknameComposeGrantsPut**](ComposeGrantsAPI.md#ApiV1AdminServersServeridStacksStacknameComposeGrantsPut) | **Put** /api/v1/admin/servers/{serverid}/stacks/{stackname}/compose-grants | Replace a stack&#39;s compose grants



## ApiV1AdminServersServeridComposeGrantsGet

> ResponseServerOverview ApiV1AdminServersServeridComposeGrantsGet(ctx, serverid).Execute()

List compose grants of a server's stacks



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

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ComposeGrantsAPI.ApiV1AdminServersServeridComposeGrantsGet(context.Background(), serverid).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ComposeGrantsAPI.ApiV1AdminServersServeridComposeGrantsGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1AdminServersServeridComposeGrantsGet`: ResponseServerOverview
	fmt.Fprintf(os.Stdout, "Response from `ComposeGrantsAPI.ApiV1AdminServersServeridComposeGrantsGet`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverid** | **int32** | Server ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1AdminServersServeridComposeGrantsGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ResponseServerOverview**](ResponseServerOverview.md)

### Authorization

[apiKey](../README.md#apiKey), [session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1AdminServersServeridStacksStacknameComposeGrantsGet

> ResponseStatus ApiV1AdminServersServeridStacksStacknameComposeGrantsGet(ctx, serverid, stackname).Execute()

Get a stack's compose grants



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
	resp, r, err := apiClient.ComposeGrantsAPI.ApiV1AdminServersServeridStacksStacknameComposeGrantsGet(context.Background(), serverid, stackname).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ComposeGrantsAPI.ApiV1AdminServersServeridStacksStacknameComposeGrantsGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1AdminServersServeridStacksStacknameComposeGrantsGet`: ResponseStatus
	fmt.Fprintf(os.Stdout, "Response from `ComposeGrantsAPI.ApiV1AdminServersServeridStacksStacknameComposeGrantsGet`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverid** | **int32** | Server ID | 
**stackname** | **string** | Stack name | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1AdminServersServeridStacksStacknameComposeGrantsGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**ResponseStatus**](ResponseStatus.md)

### Authorization

[apiKey](../README.md#apiKey), [session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1AdminServersServeridStacksStacknameComposeGrantsPut

> ResponseStatus ApiV1AdminServersServeridStacksStacknameComposeGrantsPut(ctx, serverid, stackname).Grants(grants).Execute()

Replace a stack's compose grants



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
	grants := *openapiclient.NewGrants([]string{"Build_example"}, []string{"Capabilities_example"}, []string{"ContainerNames_example"}, []string{"Devices_example"}, false, []string{"ExternalLinks_example"}, []string{"HostNamespaces_example"}, []openapiclient.HostPathGrant{*openapiclient.NewHostPathGrant("Path_example", false)}, []string{"Networks_example"}, false, []string{"Volumes_example"}) // Grants | The complete grant document

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ComposeGrantsAPI.ApiV1AdminServersServeridStacksStacknameComposeGrantsPut(context.Background(), serverid, stackname).Grants(grants).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ComposeGrantsAPI.ApiV1AdminServersServeridStacksStacknameComposeGrantsPut``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1AdminServersServeridStacksStacknameComposeGrantsPut`: ResponseStatus
	fmt.Fprintf(os.Stdout, "Response from `ComposeGrantsAPI.ApiV1AdminServersServeridStacksStacknameComposeGrantsPut`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverid** | **int32** | Server ID | 
**stackname** | **string** | Stack name | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1AdminServersServeridStacksStacknameComposeGrantsPutRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **grants** | [**Grants**](Grants.md) | The complete grant document | 

### Return type

[**ResponseStatus**](ResponseStatus.md)

### Authorization

[apiKey](../README.md#apiKey), [session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

