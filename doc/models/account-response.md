
# Account Response

sub-class of Account class, used in GetAccountResponse

## Structure

`AccountResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountHolders` | [`List<AccountHolderBase>`](../../doc/models/account-holder-base.md) | Optional | Represents the list of account holders associated with the account, including primary and secondary users. |
| `AccountIdentifier` | `string` | Optional | The unique identifier assigned to the account. Used for all account-related operations and references. |
| `AccountReferenceNumber` | `string` | Optional | The reference number associated with the account, typically used for display or reporting purposes. |
| `ProductCode` | `string` | Optional | The product code that identifies the type of account or product (e.g., card program, account type). |
| `ProductTierKey` | `int?` | Optional | The tier key for the product, indicating the account's product tier or level. |
| `CipLevel` | `string` | Optional | The Customer Identification Program (CIP) level for the account, indicating the level of identity verification completed. |
| `ProductMaterialType` | `string` | Optional | The material type of the product (e.g., "plastic", "virtual"). |
| `Currency` | `string` | Optional | The ISO 4217 currency code for the account (e.g., "USD"). |
| `Status` | `string` | Optional | The current status of the account. |
| `InstantIssue` | `bool?` | Optional | Indicates whether the account was issued instantly. |
| `StatusReasons` | `List<string>` | Optional | A list of reasons for the current account status, if any. |
| `StatusCure` | `string` | Optional | The action or process required to cure the current account status, if applicable. |
| `AccountStatusChangedDateTime` | `string` | Optional | The date and time when the account status last changed. |
| `ActivationDate` | `string` | Optional | The date and time when the account was activated. |
| `DirectDepositInformation` | [`DirectDepositInformation`](../../doc/models/direct-deposit-information.md) | Optional | Represents the direct deposit information for an account.<br>Contains the account number and routing number required to receive ACH direct deposits.<br>Used to provide customers and partners with the necessary banking details for setting up direct deposit transactions. |
| `Purses` | [`List<Purse>`](../../doc/models/purse.md) | Optional | The list of purses (sub-accounts or balances) associated with the account, including primary and additional purses. |
| `AdditionalPurses` | [`List<Purse>`](../../doc/models/purse.md) | Optional | Additional purses associated with the account, if any. |
| `TermsAcceptances` | [`List<TermsAcceptance>`](../../doc/models/terms-acceptance.md) | Optional | The list of terms and conditions acceptances for the account. |
| `FraudData` | `object` | Optional | Optional. A dictionary of key/value pairs containing fraud detection data associated with the account. |
| `AccountType` | `string` | Optional | The type of account (e.g., "personal", "business", "joint"). |
| `Language` | `string` | Optional | The preferred language for the account (e.g., "en", "es"). |
| `AccountCycleDay` | `int?` | Optional | The account cycle day, if applicable (e.g., billing or statement cycle day). |
| `AccountEligibility` | [`AccountEligibility`](../../doc/models/account-eligibility.md) | Optional | Represents the eligibility status of a Green Dot account for specific actions or changes.<br>Contains information about whether the account is eligible to update contact details such as address, email, or phone number. |
| `UpgradeKycStateData` | [`KycStateData`](../../doc/models/kyc-state-data.md) | Optional | Represents the Know Your Customer (KYC) state data for a user.<br>Contains information about OFAC (Office of Foreign Assets Control) screening status, overall KYC status, and any pending KYC gates.<br>Used to track regulatory compliance and the current state of user verification during onboarding or account management. |
| `TargetUserType` | `string` | Optional | The type of user targeted by the account (e.g., "primary", "secondary", "authorized user"). |
| `PartnerAccountId` | `string` | Optional | The partner-specific account identifier, if the account is linked to a partner system. |
| `ProductClass` | `string` | Optional | The product class for the account, indicating the broader product grouping or classification. |
| `EnrollmentSource` | `string` | Optional | The source of enrollment for the account (e.g., "web", "mobile", "partner"). |

## Example (as JSON)

```json
{
  "accountHolders": [
    {
      "user": {
        "firstName": "firstName4",
        "lastName": "lastName4",
        "dobStatus": "dobStatus2",
        "last4Identity": "last4Identity0",
        "identityType": "identityType4"
      },
      "accountHolderIdentifier": "accountHolderIdentifier8"
    },
    {
      "user": {
        "firstName": "firstName4",
        "lastName": "lastName4",
        "dobStatus": "dobStatus2",
        "last4Identity": "last4Identity0",
        "identityType": "identityType4"
      },
      "accountHolderIdentifier": "accountHolderIdentifier8"
    },
    {
      "user": {
        "firstName": "firstName4",
        "lastName": "lastName4",
        "dobStatus": "dobStatus2",
        "last4Identity": "last4Identity0",
        "identityType": "identityType4"
      },
      "accountHolderIdentifier": "accountHolderIdentifier8"
    }
  ],
  "accountIdentifier": "accountIdentifier4",
  "accountReferenceNumber": "accountReferenceNumber6",
  "productCode": "productCode4",
  "productTierKey": 200
}
```

