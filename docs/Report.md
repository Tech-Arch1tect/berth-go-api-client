# Report

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**GeneratedAt** | **time.Time** |  | 
**ImageUpdates** | [**[]StackUpdateCount**](StackUpdateCount.md) |  | 
**ScheduledJobs** | [**[]JobStatus**](JobStatus.md) |  | 
**Servers** | [**ServerSection**](ServerSection.md) |  | 
**Vulnerabilities** | [**[]StackSeverityCounts**](StackSeverityCounts.md) |  | 

## Methods

### NewReport

`func NewReport(generatedAt time.Time, imageUpdates []StackUpdateCount, scheduledJobs []JobStatus, servers ServerSection, vulnerabilities []StackSeverityCounts, ) *Report`

NewReport instantiates a new Report object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewReportWithDefaults

`func NewReportWithDefaults() *Report`

NewReportWithDefaults instantiates a new Report object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetGeneratedAt

`func (o *Report) GetGeneratedAt() time.Time`

GetGeneratedAt returns the GeneratedAt field if non-nil, zero value otherwise.

### GetGeneratedAtOk

`func (o *Report) GetGeneratedAtOk() (*time.Time, bool)`

GetGeneratedAtOk returns a tuple with the GeneratedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGeneratedAt

`func (o *Report) SetGeneratedAt(v time.Time)`

SetGeneratedAt sets GeneratedAt field to given value.


### GetImageUpdates

`func (o *Report) GetImageUpdates() []StackUpdateCount`

GetImageUpdates returns the ImageUpdates field if non-nil, zero value otherwise.

### GetImageUpdatesOk

`func (o *Report) GetImageUpdatesOk() (*[]StackUpdateCount, bool)`

GetImageUpdatesOk returns a tuple with the ImageUpdates field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImageUpdates

`func (o *Report) SetImageUpdates(v []StackUpdateCount)`

SetImageUpdates sets ImageUpdates field to given value.


### GetScheduledJobs

`func (o *Report) GetScheduledJobs() []JobStatus`

GetScheduledJobs returns the ScheduledJobs field if non-nil, zero value otherwise.

### GetScheduledJobsOk

`func (o *Report) GetScheduledJobsOk() (*[]JobStatus, bool)`

GetScheduledJobsOk returns a tuple with the ScheduledJobs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScheduledJobs

`func (o *Report) SetScheduledJobs(v []JobStatus)`

SetScheduledJobs sets ScheduledJobs field to given value.


### GetServers

`func (o *Report) GetServers() ServerSection`

GetServers returns the Servers field if non-nil, zero value otherwise.

### GetServersOk

`func (o *Report) GetServersOk() (*ServerSection, bool)`

GetServersOk returns a tuple with the Servers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServers

`func (o *Report) SetServers(v ServerSection)`

SetServers sets Servers field to given value.


### GetVulnerabilities

`func (o *Report) GetVulnerabilities() []StackSeverityCounts`

GetVulnerabilities returns the Vulnerabilities field if non-nil, zero value otherwise.

### GetVulnerabilitiesOk

`func (o *Report) GetVulnerabilitiesOk() (*[]StackSeverityCounts, bool)`

GetVulnerabilitiesOk returns a tuple with the Vulnerabilities field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVulnerabilities

`func (o *Report) SetVulnerabilities(v []StackSeverityCounts)`

SetVulnerabilities sets Vulnerabilities field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


