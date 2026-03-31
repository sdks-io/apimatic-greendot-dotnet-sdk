
# Enrollment

Represents the enrolled account details for a user.
Contains account identifiers, status, holders, purses, direct deposit information, account cycle, and KYC state data.
Used in enrollment and account retrieval APIs to provide a comprehensive view of the user's account, its status, and related entities.

## Structure

`Enrollment`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier for the enrolled account. |
| `AccountReferenceNumber` | `string` | Optional | The reference number for the account, typically used for display or partner integration. |
| `Status` | `string` | Optional | The current status of the account (e.g., "Active", "Suspended", "Closed"). |
| `AccountStatusChangedDateTime` | `string` | Optional | The date and time when the account status last changed, in ISO 8601 format. |
| `StatusReasons` | `List<string>` | Optional | A list of reasons for the current account status, providing additional context for status changes. |
| `StatusCure` | `string` | Optional | The action or condition required to cure or resolve the current account status, if applicable. |
| `DirectDepositInformation` | [`DirectDepositInformation`](../../doc/models/direct-deposit-information.md) | Optional | Represents the direct deposit information for an account.<br>Contains the account number and routing number required to receive ACH direct deposits.<br>Used to provide customers and partners with the necessary banking details for setting up direct deposit transactions. |
| `Purses` | [`List<Purse>`](../../doc/models/purse.md) | Optional | A list of purses (sub-accounts or balances) associated with the account, including balances and status. |
| `AccountHolders` | [`List<AccountHolder>`](../../doc/models/account-holder.md) | Optional | A list of account holders associated with the account, including user and payment instrument details. |
| `AccountCycleDay` | `int?` | Optional | The account cycle day, indicating the day of the month when the account cycle resets (e.g., for statements or billing). |
| `UpgradeKycStateData` | [`KycStateData`](../../doc/models/kyc-state-data.md) | Optional | Represents the Know Your Customer (KYC) state data for a user.<br>Contains information about OFAC (Office of Foreign Assets Control) screening status, overall KYC status, and any pending KYC gates.<br>Used to track regulatory compliance and the current state of user verification during onboarding or account management. |
| `KycStateData` | [`KycStateData`](../../doc/models/kyc-state-data.md) | Optional | Represents the Know Your Customer (KYC) state data for a user.<br>Contains information about OFAC (Office of Foreign Assets Control) screening status, overall KYC status, and any pending KYC gates.<br>Used to track regulatory compliance and the current state of user verification during onboarding or account management. |
| `PartnerAccountId` | `string` | Optional | The partner-specific account identifier, if the account is linked to a partner system. |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier6",
  "accountReferenceNumber": "accountReferenceNumber4",
  "status": "status4",
  "accountStatusChangedDateTime": "accountStatusChangedDateTime6",
  "statusReasons": [
    "statusReasons4",
    "statusReasons5",
    "statusReasons6"
  ]
}
```

