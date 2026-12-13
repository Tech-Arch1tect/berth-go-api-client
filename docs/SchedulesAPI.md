# \SchedulesAPI

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ApiV1SchedulesGet**](SchedulesAPI.md#ApiV1SchedulesGet) | **Get** /api/v1/schedules | List scheduled jobs
[**ApiV1SchedulesIdDelete**](SchedulesAPI.md#ApiV1SchedulesIdDelete) | **Delete** /api/v1/schedules/{id} | Delete a scheduled job
[**ApiV1SchedulesIdGet**](SchedulesAPI.md#ApiV1SchedulesIdGet) | **Get** /api/v1/schedules/{id} | Get a scheduled job
[**ApiV1SchedulesIdPausePost**](SchedulesAPI.md#ApiV1SchedulesIdPausePost) | **Post** /api/v1/schedules/{id}/pause | Pause a scheduled job
[**ApiV1SchedulesIdPut**](SchedulesAPI.md#ApiV1SchedulesIdPut) | **Put** /api/v1/schedules/{id} | Change a scheduled job
[**ApiV1SchedulesIdResumePost**](SchedulesAPI.md#ApiV1SchedulesIdResumePost) | **Post** /api/v1/schedules/{id}/resume | Resume a scheduled job
[**ApiV1SchedulesIdRunsGet**](SchedulesAPI.md#ApiV1SchedulesIdRunsGet) | **Get** /api/v1/schedules/{id}/runs | List a scheduled job&#39;s runs
[**ApiV1SchedulesIdRunsPost**](SchedulesAPI.md#ApiV1SchedulesIdRunsPost) | **Post** /api/v1/schedules/{id}/runs | Run a scheduled job now
[**ApiV1SchedulesIdRunsRunidGet**](SchedulesAPI.md#ApiV1SchedulesIdRunsRunidGet) | **Get** /api/v1/schedules/{id}/runs/{runid} | Get a scheduled job run
[**ApiV1SchedulesIdRunsRunidStepsStepidOutputGet**](SchedulesAPI.md#ApiV1SchedulesIdRunsRunidStepsStepidOutputGet) | **Get** /api/v1/schedules/{id}/runs/{runid}/steps/{stepid}/output | Get the output of a scheduled job run step
[**ApiV1SchedulesNextRunsGet**](SchedulesAPI.md#ApiV1SchedulesNextRunsGet) | **Get** /api/v1/schedules/next-runs | Preview the next runs of a schedule
[**ApiV1SchedulesPost**](SchedulesAPI.md#ApiV1SchedulesPost) | **Post** /api/v1/schedules | Create a scheduled job



## ApiV1SchedulesGet

> ResponseJobInfo ApiV1SchedulesGet(ctx).Execute()

List scheduled jobs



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
	resp, r, err := apiClient.SchedulesAPI.ApiV1SchedulesGet(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SchedulesAPI.ApiV1SchedulesGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1SchedulesGet`: ResponseJobInfo
	fmt.Fprintf(os.Stdout, "Response from `SchedulesAPI.ApiV1SchedulesGet`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1SchedulesGetRequest struct via the builder pattern


### Return type

[**ResponseJobInfo**](ResponseJobInfo.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1SchedulesIdDelete

> ResponseDeleteResponse3 ApiV1SchedulesIdDelete(ctx, id).Execute()

Delete a scheduled job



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
	id := int32(56) // int32 | Job ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SchedulesAPI.ApiV1SchedulesIdDelete(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SchedulesAPI.ApiV1SchedulesIdDelete``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1SchedulesIdDelete`: ResponseDeleteResponse3
	fmt.Fprintf(os.Stdout, "Response from `SchedulesAPI.ApiV1SchedulesIdDelete`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Job ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1SchedulesIdDeleteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ResponseDeleteResponse3**](ResponseDeleteResponse3.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1SchedulesIdGet

> ResponseJobInfo2 ApiV1SchedulesIdGet(ctx, id).Execute()

Get a scheduled job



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
	id := int32(56) // int32 | Job ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SchedulesAPI.ApiV1SchedulesIdGet(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SchedulesAPI.ApiV1SchedulesIdGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1SchedulesIdGet`: ResponseJobInfo2
	fmt.Fprintf(os.Stdout, "Response from `SchedulesAPI.ApiV1SchedulesIdGet`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Job ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1SchedulesIdGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ResponseJobInfo2**](ResponseJobInfo2.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1SchedulesIdPausePost

> ResponseJobInfo2 ApiV1SchedulesIdPausePost(ctx, id).Execute()

Pause a scheduled job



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
	id := int32(56) // int32 | Job ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SchedulesAPI.ApiV1SchedulesIdPausePost(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SchedulesAPI.ApiV1SchedulesIdPausePost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1SchedulesIdPausePost`: ResponseJobInfo2
	fmt.Fprintf(os.Stdout, "Response from `SchedulesAPI.ApiV1SchedulesIdPausePost`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Job ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1SchedulesIdPausePostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ResponseJobInfo2**](ResponseJobInfo2.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1SchedulesIdPut

> ResponseJobInfo2 ApiV1SchedulesIdPut(ctx, id).JobRequest(jobRequest).Execute()

Change a scheduled job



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
	id := int32(56) // int32 | Job ID
	jobRequest := *openapiclient.NewJobRequest("CronExpression_example", []int32{int32(123)}, "Name_example", "NotifyOn_example", []openapiclient.TargetRequest{*openapiclient.NewTargetRequest(false, int32(123), "StackName_example", []openapiclient.StepRequest{*openapiclient.NewStepRequest(false, "Type_example")})}, "Timezone_example", "WindowEnd_example") // JobRequest | Job settings; targets run in the order given

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SchedulesAPI.ApiV1SchedulesIdPut(context.Background(), id).JobRequest(jobRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SchedulesAPI.ApiV1SchedulesIdPut``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1SchedulesIdPut`: ResponseJobInfo2
	fmt.Fprintf(os.Stdout, "Response from `SchedulesAPI.ApiV1SchedulesIdPut`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Job ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1SchedulesIdPutRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **jobRequest** | [**JobRequest**](JobRequest.md) | Job settings; targets run in the order given | 

### Return type

[**ResponseJobInfo2**](ResponseJobInfo2.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1SchedulesIdResumePost

> ResponseJobInfo2 ApiV1SchedulesIdResumePost(ctx, id).Execute()

Resume a scheduled job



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
	id := int32(56) // int32 | Job ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SchedulesAPI.ApiV1SchedulesIdResumePost(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SchedulesAPI.ApiV1SchedulesIdResumePost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1SchedulesIdResumePost`: ResponseJobInfo2
	fmt.Fprintf(os.Stdout, "Response from `SchedulesAPI.ApiV1SchedulesIdResumePost`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Job ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1SchedulesIdResumePostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ResponseJobInfo2**](ResponseJobInfo2.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1SchedulesIdRunsGet

> ResponseJobRunSummary2 ApiV1SchedulesIdRunsGet(ctx, id).Page(page).PerPage(perPage).Execute()

List a scheduled job's runs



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
	id := int32(56) // int32 | Job ID
	page := int32(56) // int32 | Page number (optional) (default to 1)
	perPage := int32(56) // int32 | Number of runs per page (optional) (default to 20)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SchedulesAPI.ApiV1SchedulesIdRunsGet(context.Background(), id).Page(page).PerPage(perPage).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SchedulesAPI.ApiV1SchedulesIdRunsGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1SchedulesIdRunsGet`: ResponseJobRunSummary2
	fmt.Fprintf(os.Stdout, "Response from `SchedulesAPI.ApiV1SchedulesIdRunsGet`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Job ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1SchedulesIdRunsGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **page** | **int32** | Page number | [default to 1]
 **perPage** | **int32** | Number of runs per page | [default to 20]

### Return type

[**ResponseJobRunSummary2**](ResponseJobRunSummary2.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1SchedulesIdRunsPost

> ResponseJobRunSummary ApiV1SchedulesIdRunsPost(ctx, id).Execute()

Run a scheduled job now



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
	id := int32(56) // int32 | Job ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SchedulesAPI.ApiV1SchedulesIdRunsPost(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SchedulesAPI.ApiV1SchedulesIdRunsPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1SchedulesIdRunsPost`: ResponseJobRunSummary
	fmt.Fprintf(os.Stdout, "Response from `SchedulesAPI.ApiV1SchedulesIdRunsPost`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Job ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1SchedulesIdRunsPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ResponseJobRunSummary**](ResponseJobRunSummary.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1SchedulesIdRunsRunidGet

> ResponseJobRunDetail ApiV1SchedulesIdRunsRunidGet(ctx, id, runid).Execute()

Get a scheduled job run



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
	id := int32(56) // int32 | Job ID
	runid := int32(56) // int32 | Run ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SchedulesAPI.ApiV1SchedulesIdRunsRunidGet(context.Background(), id, runid).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SchedulesAPI.ApiV1SchedulesIdRunsRunidGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1SchedulesIdRunsRunidGet`: ResponseJobRunDetail
	fmt.Fprintf(os.Stdout, "Response from `SchedulesAPI.ApiV1SchedulesIdRunsRunidGet`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Job ID | 
**runid** | **int32** | Run ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1SchedulesIdRunsRunidGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**ResponseJobRunDetail**](ResponseJobRunDetail.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1SchedulesIdRunsRunidStepsStepidOutputGet

> ResponseOperationLogDetailData ApiV1SchedulesIdRunsRunidStepsStepidOutputGet(ctx, id, runid, stepid).Execute()

Get the output of a scheduled job run step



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
	id := int32(56) // int32 | Job ID
	runid := int32(56) // int32 | Run ID
	stepid := int32(56) // int32 | Step ID from the run's targets

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SchedulesAPI.ApiV1SchedulesIdRunsRunidStepsStepidOutputGet(context.Background(), id, runid, stepid).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SchedulesAPI.ApiV1SchedulesIdRunsRunidStepsStepidOutputGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1SchedulesIdRunsRunidStepsStepidOutputGet`: ResponseOperationLogDetailData
	fmt.Fprintf(os.Stdout, "Response from `SchedulesAPI.ApiV1SchedulesIdRunsRunidStepsStepidOutputGet`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Job ID | 
**runid** | **int32** | Run ID | 
**stepid** | **int32** | Step ID from the run&#39;s targets | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1SchedulesIdRunsRunidStepsStepidOutputGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------




### Return type

[**ResponseOperationLogDetailData**](ResponseOperationLogDetailData.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1SchedulesNextRunsGet

> ResponseNextRunsData ApiV1SchedulesNextRunsGet(ctx).CronExpression(cronExpression).Timezone(timezone).Execute()

Preview the next runs of a schedule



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
	cronExpression := "cronExpression_example" // string | Five-field cron expression
	timezone := "timezone_example" // string | IANA timezone name

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SchedulesAPI.ApiV1SchedulesNextRunsGet(context.Background()).CronExpression(cronExpression).Timezone(timezone).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SchedulesAPI.ApiV1SchedulesNextRunsGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1SchedulesNextRunsGet`: ResponseNextRunsData
	fmt.Fprintf(os.Stdout, "Response from `SchedulesAPI.ApiV1SchedulesNextRunsGet`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1SchedulesNextRunsGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cronExpression** | **string** | Five-field cron expression | 
 **timezone** | **string** | IANA timezone name | 

### Return type

[**ResponseNextRunsData**](ResponseNextRunsData.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1SchedulesPost

> ResponseJobInfo2 ApiV1SchedulesPost(ctx).JobRequest(jobRequest).Execute()

Create a scheduled job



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
	jobRequest := *openapiclient.NewJobRequest("CronExpression_example", []int32{int32(123)}, "Name_example", "NotifyOn_example", []openapiclient.TargetRequest{*openapiclient.NewTargetRequest(false, int32(123), "StackName_example", []openapiclient.StepRequest{*openapiclient.NewStepRequest(false, "Type_example")})}, "Timezone_example", "WindowEnd_example") // JobRequest | Job settings; targets run in the order given

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SchedulesAPI.ApiV1SchedulesPost(context.Background()).JobRequest(jobRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SchedulesAPI.ApiV1SchedulesPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1SchedulesPost`: ResponseJobInfo2
	fmt.Fprintf(os.Stdout, "Response from `SchedulesAPI.ApiV1SchedulesPost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1SchedulesPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **jobRequest** | [**JobRequest**](JobRequest.md) | Job settings; targets run in the order given | 

### Return type

[**ResponseJobInfo2**](ResponseJobInfo2.md)

### Authorization

[session](../README.md#session), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

