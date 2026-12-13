# \NotificationsAPI

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ApiV1AdminNotificationDestinationsGet**](NotificationsAPI.md#ApiV1AdminNotificationDestinationsGet) | **Get** /api/v1/admin/notification-destinations | List notification destinations
[**ApiV1AdminNotificationDestinationsIdDelete**](NotificationsAPI.md#ApiV1AdminNotificationDestinationsIdDelete) | **Delete** /api/v1/admin/notification-destinations/{id} | Delete a notification destination
[**ApiV1AdminNotificationDestinationsIdPut**](NotificationsAPI.md#ApiV1AdminNotificationDestinationsIdPut) | **Put** /api/v1/admin/notification-destinations/{id} | Change a notification destination
[**ApiV1AdminNotificationDestinationsIdTestPost**](NotificationsAPI.md#ApiV1AdminNotificationDestinationsIdTestPost) | **Post** /api/v1/admin/notification-destinations/{id}/test | Send a test notification
[**ApiV1AdminNotificationDestinationsPost**](NotificationsAPI.md#ApiV1AdminNotificationDestinationsPost) | **Post** /api/v1/admin/notification-destinations | Create a notification destination
[**ApiV1NotificationDestinationsGet**](NotificationsAPI.md#ApiV1NotificationDestinationsGet) | **Get** /api/v1/notification-destinations | List notification destinations to choose for a job



## ApiV1AdminNotificationDestinationsGet

> ResponseDestinationInfo ApiV1AdminNotificationDestinationsGet(ctx).Execute()

List notification destinations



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
	resp, r, err := apiClient.NotificationsAPI.ApiV1AdminNotificationDestinationsGet(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.ApiV1AdminNotificationDestinationsGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1AdminNotificationDestinationsGet`: ResponseDestinationInfo
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.ApiV1AdminNotificationDestinationsGet`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1AdminNotificationDestinationsGetRequest struct via the builder pattern


### Return type

[**ResponseDestinationInfo**](ResponseDestinationInfo.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1AdminNotificationDestinationsIdDelete

> ResponseDeleteResponse4 ApiV1AdminNotificationDestinationsIdDelete(ctx, id).Execute()

Delete a notification destination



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
	id := int32(56) // int32 | Destination ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.ApiV1AdminNotificationDestinationsIdDelete(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.ApiV1AdminNotificationDestinationsIdDelete``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1AdminNotificationDestinationsIdDelete`: ResponseDeleteResponse4
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.ApiV1AdminNotificationDestinationsIdDelete`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Destination ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1AdminNotificationDestinationsIdDeleteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ResponseDeleteResponse4**](ResponseDeleteResponse4.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1AdminNotificationDestinationsIdPut

> ResponseDestinationInfo2 ApiV1AdminNotificationDestinationsIdPut(ctx, id).DestinationRequest(destinationRequest).Execute()

Change a notification destination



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
	id := int32(56) // int32 | Destination ID
	destinationRequest := *openapiclient.NewDestinationRequest([]string{"EmailAddresses_example"}, "Kind_example", "Name_example", "WebhookUrl_example") // DestinationRequest | Destination settings

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.ApiV1AdminNotificationDestinationsIdPut(context.Background(), id).DestinationRequest(destinationRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.ApiV1AdminNotificationDestinationsIdPut``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1AdminNotificationDestinationsIdPut`: ResponseDestinationInfo2
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.ApiV1AdminNotificationDestinationsIdPut`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Destination ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1AdminNotificationDestinationsIdPutRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **destinationRequest** | [**DestinationRequest**](DestinationRequest.md) | Destination settings | 

### Return type

[**ResponseDestinationInfo2**](ResponseDestinationInfo2.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1AdminNotificationDestinationsIdTestPost

> ResponseDelivery ApiV1AdminNotificationDestinationsIdTestPost(ctx, id).Execute()

Send a test notification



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
	id := int32(56) // int32 | Destination ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.ApiV1AdminNotificationDestinationsIdTestPost(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.ApiV1AdminNotificationDestinationsIdTestPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1AdminNotificationDestinationsIdTestPost`: ResponseDelivery
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.ApiV1AdminNotificationDestinationsIdTestPost`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Destination ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1AdminNotificationDestinationsIdTestPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ResponseDelivery**](ResponseDelivery.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1AdminNotificationDestinationsPost

> ResponseDestinationInfo2 ApiV1AdminNotificationDestinationsPost(ctx).DestinationRequest(destinationRequest).Execute()

Create a notification destination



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
	destinationRequest := *openapiclient.NewDestinationRequest([]string{"EmailAddresses_example"}, "Kind_example", "Name_example", "WebhookUrl_example") // DestinationRequest | Destination settings

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.ApiV1AdminNotificationDestinationsPost(context.Background()).DestinationRequest(destinationRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.ApiV1AdminNotificationDestinationsPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1AdminNotificationDestinationsPost`: ResponseDestinationInfo2
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.ApiV1AdminNotificationDestinationsPost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1AdminNotificationDestinationsPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **destinationRequest** | [**DestinationRequest**](DestinationRequest.md) | Destination settings | 

### Return type

[**ResponseDestinationInfo2**](ResponseDestinationInfo2.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1NotificationDestinationsGet

> ResponseDestinationOption ApiV1NotificationDestinationsGet(ctx).Execute()

List notification destinations to choose for a job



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
	resp, r, err := apiClient.NotificationsAPI.ApiV1NotificationDestinationsGet(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.ApiV1NotificationDestinationsGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1NotificationDestinationsGet`: ResponseDestinationOption
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.ApiV1NotificationDestinationsGet`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1NotificationDestinationsGetRequest struct via the builder pattern


### Return type

[**ResponseDestinationOption**](ResponseDestinationOption.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

