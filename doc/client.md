
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| DefaultHost | `string` | *Default*: `"www.example.com"` |
| Environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.Production`** |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(100)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| LogBuilder | [`LogBuilder`](../doc/log-builder.md) | Represents the logging configuration builder for API calls |
| CustomHeaderAuthenticationCredentials | [`CustomHeaderAuthenticationCredentials`](auth/custom-header-signature.md) | The Credentials Setter for Custom Header Signature |

The API client can be initialized as follows:

## Code-Based Initialization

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

## Configuration-Based Initialization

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

See the [Configuration-Based Initialization](../doc/configuration-based-initialization.md) section for details.

## Gd.Bos.V1Client Class

The gateway for the SDK. This class acts as a factory for the Apis and also holds the configuration of the SDK.

### Controllers

| Name | Description |
|  --- | --- |
| AbTestingAdminApi | Gets AbTestingAdminApi. |
| AccountApi | Gets AccountApi. |
| AdjustmentApi | Gets AdjustmentApi. |
| AffiliateApi | Gets AffiliateApi. |
| AmmRuleApi | Gets AmmRuleApi. |
| AuthenticationApi | Gets AuthenticationApi. |
| BillPayApi | Gets BillPayApi. |
| BusinessProfileApi | Gets BusinessProfileApi. |
| CardOptionApi | Gets CardOptionApi. |
| CareCaseApi | Gets CareCaseApi. |
| CashbackRewardApi | Gets CashbackRewardApi. |
| CategorizeTransactionApi | Gets CategorizeTransactionApi. |
| ContactVerificationApi | Gets ContactVerificationApi. |
| CreditBuilderApi | Gets CreditBuilderApi. |
| CustomCardApi | Gets CustomCardApi. |
| DeviceVerificationApi | Gets DeviceVerificationApi. |
| DirectDepositApi | Gets DirectDepositApi. |
| DisbursementApi | Gets DisbursementApi. |
| DisputeAutomationApi | Gets DisputeAutomationApi. |
| ECashApi | Gets ECashApi. |
| EGiftApi | Gets EGiftApi. |
| EnrollmentsApi | Gets EnrollmentsApi. |
| EventApi | Gets EventApi. |
| ExperianApi | Gets ExperianApi. |
| ExternalAccountApi | Gets ExternalAccountApi. |
| ExternalCardsApi | Gets ExternalCardsApi. |
| FeatureEligibilityApi | Gets FeatureEligibilityApi. |
| FeeApi | Gets FeeApi. |
| GuestVerificationApi | Gets GuestVerificationApi. |
| HealthCheckApi | Gets HealthCheckApi. |
| HostedUserExperienceApi | Gets HostedUserExperienceApi. |
| InterestRateApi | Gets InterestRateApi. |
| KycApi | Gets KycApi. |
| LocatorApi | Gets LocatorApi. |
| NotificationApi | Gets NotificationApi. |
| OrderApi | Gets OrderApi. |
| PaperCheckApi | Gets PaperCheckApi. |
| PaymentApi | Gets PaymentApi. |
| PaymentInstrumentApi | Gets PaymentInstrumentApi. |
| PaymentInstrumentTokenApi | Gets PaymentInstrumentTokenApi. |
| PaymentInstrumentVgsApi | Gets PaymentInstrumentVgsApi. |
| ProductFeatureLimitsApi | Gets ProductFeatureLimitsApi. |
| ProductsApi | Gets ProductsApi. |
| ProgramApi | Gets ProgramApi. |
| PurseApi | Gets PurseApi. |
| SccApi | Gets SccApi. |
| SccEligibilitiesApi | Gets SccEligibilitiesApi. |
| TokenManagementApi | Gets TokenManagementApi. |
| TransactionEventApi | Gets TransactionEventApi. |
| TransactionsApi | Gets TransactionsApi. |
| TransfersApi | Gets TransfersApi. |
| UsersApi | Gets UsersApi. |
| VipFeatureApi | Gets VipFeatureApi. |
| HealthChecksApi | Gets HealthChecksApi. |

### Properties

| Name | Description | Type |
|  --- | --- | --- |
| HttpClientConfiguration | Gets the configuration of the Http Client associated with this client. | [`IHttpClientConfiguration`](../doc/http-client-configuration.md) |
| Timeout | Http client timeout. | `TimeSpan` |
| Environment | Current API environment. | `Environment` |
| DefaultHost | DefaultHost value. | `string` |
| CustomHeaderAuthenticationCredentials | Gets the credentials to use with CustomHeaderAuthentication. | [`ICustomHeaderAuthenticationCredentials`](auth/custom-header-signature.md) |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `GetBaseUri(Server alias = Server.Default)` | Gets the URL for a particular alias in the current environment and appends it with template parameters. | `string` |
| `ToBuilder()` | Creates an object of the Gd.Bos.V1Client using the values provided for the builder. | `Builder` |

## Gd.Bos.V1Client Builder Class

Class to build instances of Gd.Bos.V1Client.

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `HttpClientConfiguration(Action<`[`HttpClientConfiguration.Builder`](../doc/http-client-configuration-builder.md)`> action)` | Gets the configuration of the Http Client associated with this client. | `Builder` |
| `Timeout(TimeSpan timeout)` | Http client timeout. | `Builder` |
| `Environment(Environment environment)` | Current API environment. | `Builder` |
| `DefaultHost(string defaultHost)` | DefaultHost value. | `Builder` |
| `CustomHeaderAuthenticationCredentials(Action<CustomHeaderAuthenticationModel.Builder> action)` | Sets credentials for CustomHeaderAuthentication. | `Builder` |

