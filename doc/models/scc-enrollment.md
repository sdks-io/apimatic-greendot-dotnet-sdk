
# Scc Enrollment

Represents the details of a Secure Credit Card (SCC) enrollment, including account identifiers, status, direct deposit information, purses, account holders, and credit line range.
Used as part of the SCC enrollment response to provide a comprehensive view of the enrolled account.

## Structure

`SccEnrollment`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier (UID or GUID) for the enrolled SCC account. |
| `AccountReferenceNumber` | `string` | Optional | The reference number associated with the SCC account, used for partner or customer reference. |
| `Status` | `string` | Optional | The current status of the SCC account (e.g., "Active", "Pending", "Closed"). |
| `AccountStatusChangedDateTime` | `string` | Optional | The date and time when the account status was last changed, in ISO 8601 format. |
| `StatusReasons` | `List<string>` | Optional | A list of reasons describing the current status of the SCC account. |
| `StatusCure` | `string` | Optional | The cure or remediation action associated with the current account status, if applicable. |
| `DirectDepositInformation` | [`DirectDepositInformation`](../../doc/models/direct-deposit-information.md) | Optional | Represents the direct deposit information for an account.<br>Contains the account number and routing number required to receive ACH direct deposits.<br>Used to provide customers and partners with the necessary banking details for setting up direct deposit transactions. |
| `Purses` | [`List<Purse>`](../../doc/models/purse.md) | Optional | The list of purses (sub-accounts or balance containers) associated with the SCC account. |
| `AccountHolders` | [`List<AccountHolder>`](../../doc/models/account-holder.md) | Optional | The list of account holders associated with the SCC account. |
| `CreditLineRange` | [`CreditLineRange`](../../doc/models/credit-line-range.md) | Optional | Represents the minimum and maximum credit line values for a Secure Credit Card (SCC) account.<br>Used to indicate the eligible credit line range determined during enrollment or account management. |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier4",
  "accountReferenceNumber": "accountReferenceNumber6",
  "status": "status6",
  "accountStatusChangedDateTime": "accountStatusChangedDateTime8",
  "statusReasons": [
    "statusReasons2"
  ]
}
```

