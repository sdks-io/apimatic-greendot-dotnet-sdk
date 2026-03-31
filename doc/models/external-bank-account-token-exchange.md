
# External Bank Account Token Exchange

Represents the data required to exchange or link an external bank account token with an internal account.
Contains institution and account identifiers, provider type, and customer information.
Used to facilitate secure token exchange and account linking with third-party aggregators (such as Plaid or Finicity) for external bank account verification and integration.

## Structure

`ExternalBankAccountTokenExchange`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `InstitutionId` | `string` | Optional | The unique identifier of the external financial institution (as provided by the aggregator). |
| `InstitutionName` | `string` | Optional | The name of the external financial institution. |
| `ExternalBankAccountId` | `string` | Optional | The unique identifier of the external bank account (as provided by the aggregator). |
| `Externalaccountprovider` | [`Externalaccountprovider?`](../../doc/models/externalaccountprovider.md) | Optional | The type of external account provider (e.g., Plaid, Finicity) used for the token exchange. |
| `CustomerId` | `string` | Optional | The unique identifier of the customer in the internal system. |
| `AccountId` | `string` | Optional | The unique identifier of the internal account to be linked with the external bank account. |

## Example (as JSON)

```json
{
  "institutionId": "institutionId2",
  "institutionName": "institutionName6",
  "externalBankAccountId": "externalBankAccountId2",
  "externalaccountprovider": 0,
  "customerId": "customerId2"
}
```

