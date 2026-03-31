# Health Checks

```csharp
HealthChecksApi healthChecksApi = client.HealthChecksApi;
```

## Class Name

`HealthChecksApi`

## Methods

* [Liveness Health Check](../../doc/controllers/health-checks.md#liveness-health-check)
* [Readiness Health Check](../../doc/controllers/health-checks.md#readiness-health-check)
* [Uncached Readiness Health Check](../../doc/controllers/health-checks.md#uncached-readiness-health-check)
* [Startup Health Check](../../doc/controllers/health-checks.md#startup-health-check)
* [Synthetic Validation Health Check](../../doc/controllers/health-checks.md#synthetic-validation-health-check)
* [Config Health Check](../../doc/controllers/health-checks.md#config-health-check)
* [Env Health Check](../../doc/controllers/health-checks.md#env-health-check)
* [Version Health Check](../../doc/controllers/health-checks.md#version-health-check)
* [Always Encrypted Column Health Check](../../doc/controllers/health-checks.md#always-encrypted-column-health-check)
* [Downstream Health Check](../../doc/controllers/health-checks.md#downstream-health-check)
* [Collections Health Check](../../doc/controllers/health-checks.md#collections-health-check)
* [File System Health Check](../../doc/controllers/health-checks.md#file-system-health-check)


# Liveness Health Check

Checks the application liveness. This is used to determine if the service needs to be restarted.

```csharp
LivenessHealthCheckAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.HealthzLiveResponse](../../doc/models/healthz-live-response.md).

## Example Usage

```csharp
try
{
    ApiResponse<HealthzLiveResponse> result = await healthChecksApi.LivenessHealthCheckAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is HealthzLive503ErrorException)
    {
       // TODO: Handle HealthzLive503ErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 503 | Unhealthy | [`HealthzLive503ErrorException`](../../doc/models/healthz-live-503-error-exception.md) |


# Readiness Health Check

Checks the application readiness. This is used to know when the service is ready to take request, based on its dependencies.

```csharp
ReadinessHealthCheckAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.HealthzReadyResponse](../../doc/models/healthz-ready-response.md).

## Example Usage

```csharp
try
{
    ApiResponse<HealthzReadyResponse> result = await healthChecksApi.ReadinessHealthCheckAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is HealthzReady503ErrorException)
    {
       // TODO: Handle HealthzReady503ErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 503 | Unhealthy | [`HealthzReady503ErrorException`](../../doc/models/healthz-ready-503-error-exception.md) |


# Uncached Readiness Health Check

Checks the application readiness. This is used to know when the service is ready to take request, based on its dependencies.

```csharp
UncachedReadinessHealthCheckAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.HealthzReadyUncachedResponse](../../doc/models/healthz-ready-uncached-response.md).

## Example Usage

```csharp
try
{
    ApiResponse<HealthzReadyUncachedResponse> result = await healthChecksApi.UncachedReadinessHealthCheckAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is HealthzReadyUncached503ErrorException)
    {
       // TODO: Handle HealthzReadyUncached503ErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 503 | Unhealthy | [`HealthzReadyUncached503ErrorException`](../../doc/models/healthz-ready-uncached-503-error-exception.md) |


# Startup Health Check

Checks the application startup. This is used to determine if the service has successfully started.

```csharp
StartupHealthCheckAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.HealthzStartupResponse](../../doc/models/healthz-startup-response.md).

## Example Usage

```csharp
try
{
    ApiResponse<HealthzStartupResponse> result = await healthChecksApi.StartupHealthCheckAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is HealthzStartup503ErrorException)
    {
       // TODO: Handle HealthzStartup503ErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 503 | Unhealthy | [`HealthzStartup503ErrorException`](../../doc/models/healthz-startup-503-error-exception.md) |


# Synthetic Validation Health Check

Validates the critical application operations. This is used to execute certain operations that are critical to the business without causing side effects.

```csharp
SyntheticValidationHealthCheckAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.HealthzValidateResponse](../../doc/models/healthz-validate-response.md).

## Example Usage

```csharp
try
{
    ApiResponse<HealthzValidateResponse> result = await healthChecksApi.SyntheticValidationHealthCheckAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is HealthzValidate503ErrorException)
    {
       // TODO: Handle HealthzValidate503ErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 503 | Unhealthy | [`HealthzValidate503ErrorException`](../../doc/models/healthz-validate-503-error-exception.md) |


# Config Health Check

Returns the application's config

```csharp
ConfigHealthCheckAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.HealthzConfigResponse](../../doc/models/healthz-config-response.md).

## Example Usage

```csharp
try
{
    ApiResponse<HealthzConfigResponse> result = await healthChecksApi.ConfigHealthCheckAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Env Health Check

Returns the application's environment variables

```csharp
EnvHealthCheckAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.HealthzEnvResponse](../../doc/models/healthz-env-response.md).

## Example Usage

```csharp
try
{
    ApiResponse<HealthzEnvResponse> result = await healthChecksApi.EnvHealthCheckAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Version Health Check

Returns the application's version

```csharp
VersionHealthCheckAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.HealthzVersionResponse](../../doc/models/healthz-version-response.md).

## Example Usage

```csharp
try
{
    ApiResponse<HealthzVersionResponse> result = await healthChecksApi.VersionHealthCheckAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Always Encrypted Column Health Check

Returns whether or not an encrypted column can be read

```csharp
AlwaysEncryptedColumnHealthCheckAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.HealthzAlwaysencryptedcolumnResponse](../../doc/models/healthz-alwaysencryptedcolumn-response.md).

## Example Usage

```csharp
try
{
    ApiResponse<HealthzAlwaysencryptedcolumnResponse> result = await healthChecksApi.AlwaysEncryptedColumnHealthCheckAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Downstream Health Check

Returns the result of health checks against downstream services

```csharp
DownstreamHealthCheckAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.HealthzDownstreamResponse](../../doc/models/healthz-downstream-response.md).

## Example Usage

```csharp
try
{
    ApiResponse<HealthzDownstreamResponse> result = await healthChecksApi.DownstreamHealthCheckAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Collections Health Check

Returns the result of health checks against collections

```csharp
CollectionsHealthCheckAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.HealthzCollectionsResponse](../../doc/models/healthz-collections-response.md).

## Example Usage

```csharp
try
{
    ApiResponse<HealthzCollectionsResponse> result = await healthChecksApi.CollectionsHealthCheckAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# File System Health Check

Returns the result of health checks against the file system

```csharp
FileSystemHealthCheckAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.HealthzFilesystemResponse](../../doc/models/healthz-filesystem-response.md).

## Example Usage

```csharp
try
{
    ApiResponse<HealthzFilesystemResponse> result = await healthChecksApi.FileSystemHealthCheckAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

