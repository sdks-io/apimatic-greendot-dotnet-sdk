
# Ach Link External Account Request

Represents a request to link an external bank account to a Green Dot account for ACH (Automated Clearing House) transfers.
Contains the public token from the external account provider, a list of selected external bank accounts to link,
and the provider type (e.g., Plaid, Finicity). Used to securely exchange tokens and establish connectivity for ACH funding or withdrawal.

## Structure

`AchLinkExternalAccountRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PublicToken` | `string` | Optional | The public token received from the external account provider (e.g., Plaid) after user authentication.<br>Used to securely exchange for access tokens and retrieve account details. |
| `SelectedBankAccounts` | [`List<ExternalBankAccountTokenExchange>`](../../doc/models/external-bank-account-token-exchange.md) | Optional | A list of external bank accounts selected by the user to be linked.<br>Each entry contains institution and account identifiers, provider type, and customer/account references. |
| `ExternalAccountProvider` | [`ExternalAccountProvider1?`](../../doc/models/external-account-provider-1.md) | Optional | The type of external account provider (e.g., Plaid, Finicity) used for token exchange and account linking. |

## Example (as JSON)

```json
{
  "publicToken": "publicToken0",
  "selectedBankAccounts": [
    {
      "institutionId": "institutionId0",
      "institutionName": "institutionName4",
      "externalBankAccountId": "externalBankAccountId0",
      "externalaccountprovider": 2,
      "customerId": "customerId0"
    },
    {
      "institutionId": "institutionId0",
      "institutionName": "institutionName4",
      "externalBankAccountId": "externalBankAccountId0",
      "externalaccountprovider": 2,
      "customerId": "customerId0"
    }
  ],
  "externalAccountProvider": 1
}
```

