
# Get Account for Showcase Response Error Exception

Represents the response containing summary and status information for an account showcase view.

*This model accepts additional fields of type object.*

## Structure

`GetAccountForShowcaseResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier for the account. |
| `AccountStatus` | [`AccountStatus?`](../../doc/models/account-status.md) | Optional | The current status of the account (e.g., Pending, Normal, Restricted, Closed, Locked). |
| `AccountCreateDate` | `DateTime?` | Optional | The date and time when the account was created. |
| `AccountBillCycleDay` | `int?` | Optional | The billing cycle day for the account. |
| `AccountStatusChangeDate` | `DateTime?` | Optional | The date and time when the account status last changed. |
| `ProductCode` | `string` | Optional | The product code associated with the account. |
| `IsOptIn` | `bool?` | Optional | Indicates whether the account holder has opted in to a specific feature or program. |
| `CurrentFeature` | `string` | Optional | The current feature or promotion associated with the account, if any. |
| `TermsAcceptances` | [`List<TermsAcceptance>`](../../doc/models/terms-acceptance.md) | Optional | The list of terms and conditions acceptances for the account. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier4",
  "accountStatus": 0,
  "accountCreateDate": "2016-03-13T12:52:32.123Z",
  "accountBillCycleDay": 34,
  "accountStatusChangeDate": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

