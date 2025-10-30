
# Getting Started with FDX API

## Introduction

Financial Data Exchange V6.2.0 Consent API

## Install the Package

If you are building with .NET CLI tools then you can also use the following command:

```bash
dotnet add package FdxApiSDK-csharp --version 1.0.0
```

You can also view the package at:
https://www.nuget.org/packages/FdxApiSDK-csharp/1.0.0

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Environment | `Environment` | The API environment. <br> **Default: `Environment.Production`** |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(100)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| LogBuilder | [`LogBuilder`](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/log-builder.md) | Represents the logging configuration builder for API calls |
| BearerAuthCredentials | [`BearerAuthCredentials`](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |
| TaxBasicAuthCredentials | [`TaxBasicAuthCredentials`](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/auth/basic-authentication.md) | The Credentials Setter for Basic Authentication |

The API client can be initialized as follows:

```csharp
using FdxApi.Standard;
using FdxApi.Standard.Authentication;
using Microsoft.Extensions.Logging;

namespace ConsoleApp;

FdxApiClient client = new FdxApiClient.Builder()
    .BearerAuthCredentials(
        new BearerAuthModel.Builder(
            "AccessToken"
        )
        .Build())
    .TaxBasicAuthCredentials(
        new TaxBasicAuthModel.Builder(
            "Username",
            "Password"
        )
        .Build())
    .Environment(FdxApi.Standard.Environment.Production)
    .LoggingConfig(config => config
        .LogLevel(LogLevel.Information)
        .RequestConfig(reqConfig => reqConfig.Body(true))
        .ResponseConfig(respConfig => respConfig.Headers(true))
    )
    .Build();
```

## Authorization

This API uses the following authentication schemes.

* [`bearerAuth (OAuth 2 Bearer token)`](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/auth/oauth-2-bearer-token.md)
* [`TaxBasicAuth (Basic Authentication)`](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/auth/basic-authentication.md)

## List of APIs

* [User Consent](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/controllers/user-consent.md)
* [Account Information](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/controllers/account-information.md)
* [Account Statements](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/controllers/account-statements.md)
* [Account Transactions](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/controllers/account-transactions.md)
* [Money Movement](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/controllers/money-movement.md)
* [Personal Information](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/controllers/personal-information.md)
* [Reward Program Categories](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/controllers/reward-program-categories.md)
* [Reward Program Information](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/controllers/reward-program-information.md)
* [Event Notifications](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/controllers/event-notifications.md)
* [Fraud Notification](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/controllers/fraud-notification.md)
* [Internal Transfers](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/controllers/internal-transfers.md)
* [Payee Management](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/controllers/payee-management.md)
* [Payment Initiation Parties](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/controllers/payment-initiation-parties.md)
* [Recurring Payments](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/controllers/recurring-payments.md)
* [Payroll Information](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/controllers/payroll-information.md)
* [Submit Tax Forms](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/controllers/submit-tax-forms.md)
* [Tax Forms](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/controllers/tax-forms.md)
* [Resource Information](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/controllers/resource-information.md)
* [Meta](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/controllers/meta.md)
* [Payments](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/controllers/payments.md)
* [Recipients](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/controllers/recipients.md)

## SDK Infrastructure

### Configuration

* [HttpClientConfiguration](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/http-client-configuration.md)
* [HttpClientConfigurationBuilder](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/http-client-configuration-builder.md)
* [LogBuilder](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/log-builder.md)
* [LogRequestBuilder](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/log-request-builder.md)
* [LogResponseBuilder](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/log-response-builder.md)
* [ProxyConfigurationBuilder](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/proxy-configuration-builder.md)

### HTTP

* [HttpCallback](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/http-callback.md)
* [HttpContext](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/http-context.md)
* [HttpRequest](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/http-request.md)
* [HttpResponse](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/api-exception.md)
* [ApiResponse](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/api-response.md)
* [ApiHelper](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/api-helper.md)
* [CustomDateTimeConverter](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/custom-date-time-converter.md)
* [UnixDateTimeConverter](https://www.github.com/sdks-io/fdx-api-dotnet-sdk/tree/1.0.0/doc/unix-date-time-converter.md)

