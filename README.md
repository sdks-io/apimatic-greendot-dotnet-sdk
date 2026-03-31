
# Getting Started with Gd.Bos.V1

## Introduction

Green Dot BaaS Partner API

## Install the Package

If you are building with .NET CLI tools then you can also use the following command:

```bash
dotnet add package ApimaticGreendotSDK --version 0.0.1
```

You can also view the package at:
https://www.nuget.org/packages/ApimaticGreendotSDK/0.0.1

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| DefaultHost | `string` | *Default*: `"www.example.com"` |
| Environment | [`Environment`](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/README.md#environments) | The API environment. <br> **Default: `Environment.Production`** |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(100)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| LogBuilder | [`LogBuilder`](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/log-builder.md) | Represents the logging configuration builder for API calls |
| CustomHeaderAuthenticationCredentials | [`CustomHeaderAuthenticationCredentials`](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/auth/custom-header-signature.md) | The Credentials Setter for Custom Header Signature |

The API client can be initialized as follows:

### Code-Based Initialization

```csharp
using GdBosV1.Standard;
using GdBosV1.Standard.Authentication;
using Microsoft.Extensions.Logging;

namespace ConsoleApp;

GdBosV1Client client = new GdBosV1Client.Builder()
    .CustomHeaderAuthenticationCredentials(
        new CustomHeaderAuthenticationModel.Builder(
            "Authorization"
        )
        .Build())
    .HttpClientConfig(httpClientConfig =>
        httpClientConfig.Timeout(TimeSpan.FromSeconds(100)))
    .Environment(GdBosV1.Standard.Environment.Production)
    .DefaultHost("www.example.com")
    .LoggingConfig(config => config
        .LogLevel(LogLevel.Information)
        .RequestConfig(reqConfig => reqConfig.Body(true))
        .ResponseConfig(respConfig => respConfig.Headers(true))
    )
    .Build();
```

### Configuration-Based Initialization

```csharp
using GdBosV1.Standard;
using Microsoft.Extensions.Configuration;

namespace ConsoleApp;

// Build the IConfiguration using .NET conventions (JSON, environment, etc.)
var configuration = new ConfigurationBuilder()
    .AddJsonFile("config.json")
    .AddEnvironmentVariables() // [optional] read environment variables
    .Build();

// Instantiate your SDK and configure it from IConfiguration
var client = GdBosV1Client
    .FromConfiguration(configuration.GetSection("GdBosV1"));
```

See the [Configuration-Based Initialization](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/configuration-based-initialization.md) section for details.

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| Production | **Default** |

## Authorization

This API uses the following authentication schemes.

* [`Bearer (Custom Header Signature)`](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/auth/custom-header-signature.md)

## List of APIs

* [Health Checks](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/health-checks.md)
* [AB Testing Admin](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/ab-testing-admin.md)
* [Account](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/account.md)
* [Adjustment](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/adjustment.md)
* [Affiliate](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/affiliate.md)
* [AMM Rule](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/amm-rule.md)
* [Authentication](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/authentication.md)
* [Bill Pay](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/bill-pay.md)
* [Business Profile](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/business-profile.md)
* [Card Option](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/card-option.md)
* [Care Case](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/care-case.md)
* [Cashback Reward](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/cashback-reward.md)
* [Categorize Transaction](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/categorize-transaction.md)
* [Contact Verification](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/contact-verification.md)
* [Credit Builder](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/credit-builder.md)
* [Custom Card](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/custom-card.md)
* [Device Verification](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/device-verification.md)
* [Direct Deposit](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/direct-deposit.md)
* [Disbursement](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/disbursement.md)
* [Dispute Automation](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/dispute-automation.md)
* [E Cash](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/e-cash.md)
* [E Gift](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/e-gift.md)
* [Enrollments](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/enrollments.md)
* [Event](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/event.md)
* [Experian](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/experian.md)
* [External Account](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/external-account.md)
* [External Cards](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/external-cards.md)
* [Feature Eligibility](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/feature-eligibility.md)
* [Fee](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/fee.md)
* [Guest Verification](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/guest-verification.md)
* [Health Check](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/health-check.md)
* [Hosted User Experience](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/hosted-user-experience.md)
* [Interest Rate](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/interest-rate.md)
* [Kyc](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/kyc.md)
* [Locator](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/locator.md)
* [Notification](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/notification.md)
* [Order](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/order.md)
* [Paper Check](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/paper-check.md)
* [Payment](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/payment.md)
* [Payment Instrument](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/payment-instrument.md)
* [Payment Instrument Token](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/payment-instrument-token.md)
* [Payment Instrument Vgs](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/payment-instrument-vgs.md)
* [Product Feature Limits](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/product-feature-limits.md)
* [Products](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/products.md)
* [Program](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/program.md)
* [Purse](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/purse.md)
* [Scc](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/scc.md)
* [Scc Eligibilities](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/scc-eligibilities.md)
* [Token Management](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/token-management.md)
* [Transaction Event](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/transaction-event.md)
* [Transactions](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/transactions.md)
* [Transfers](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/transfers.md)
* [Users](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/users.md)
* [VIP Feature](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/controllers/vip-feature.md)

## SDK Infrastructure

### Configuration

* [Configuration-Based Initialization](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/configuration-based-initialization.md)
* [HttpClientConfiguration](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/http-client-configuration.md)
* [HttpClientConfigurationBuilder](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/http-client-configuration-builder.md)
* [LogBuilder](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/log-builder.md)
* [LogRequestBuilder](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/log-request-builder.md)
* [LogResponseBuilder](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/log-response-builder.md)
* [ProxyConfigurationBuilder](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/proxy-configuration-builder.md)

### HTTP

* [HttpCallback](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/http-callback.md)
* [HttpContext](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/http-context.md)
* [HttpRequest](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/http-request.md)
* [HttpResponse](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/api-exception.md)
* [ApiResponse](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/api-response.md)
* [ApiHelper](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/api-helper.md)
* [CustomDateTimeConverter](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/custom-date-time-converter.md)
* [UnixDateTimeConverter](https://www.github.com/sdks-io/apimatic-greendot-dotnet-sdk/tree/0.0.1/doc/unix-date-time-converter.md)

