
# Retail Card Enrollment Response Error Exception

Represents the response returned after a successful retail card enrollment operation.
Contains account identifiers, status, direct deposit information, purses, account holders, and activation details.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`RetailCardEnrollmentResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier (UID or GUID) for the enrolled account. |
| `AccountReferenceNumber` | `string` | Optional | The reference number associated with the account, used for partner or customer reference. |
| `Status` | `string` | Optional | The current status of the account. |
| `AccountStatusChangedDateTime` | `string` | Optional | The date and time when the account status was last changed. |
| `StatusReasons` | `List<string>` | Optional | A list of reasons describing the current status of the account. |
| `StatusCure` | `string` | Optional | The cure or remediation action associated with the current account status, if applicable. |
| `DirectDepositInformation` | [`DirectDepositInformation`](../../doc/models/direct-deposit-information.md) | Optional | Represents the direct deposit information for an account.<br>Contains the account number and routing number required to receive ACH direct deposits.<br>Used to provide customers and partners with the necessary banking details for setting up direct deposit transactions. |
| `Purses` | [`List<Purse>`](../../doc/models/purse.md) | Optional | The list of purses (sub-accounts or balance containers) associated with the account. |
| `AccountHolders` | [`List<AccountHolder>`](../../doc/models/account-holder.md) | Optional | The list of account holders associated with the account. |
| `AccountCycleDay` | `int?` | Optional | The account cycle day, typically used for billing or statement cycles. |
| `PaymentInstrumentIdentifier` | `string` | Optional | The identifier for the primary payment instrument associated with the account. |
| `ActivationStatus` | `string` | Optional | The activation status of the account. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier0",
  "accountReferenceNumber": "accountReferenceNumber0",
  "status": "status0",
  "accountStatusChangedDateTime": "accountStatusChangedDateTime2",
  "statusReasons": [
    "statusReasons8",
    "statusReasons9",
    "statusReasons0"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

