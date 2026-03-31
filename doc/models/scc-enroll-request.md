
# Scc Enroll Request

Represents a request to enroll a Secure Credit Card (SCC) account.
Contains account details, SCC creation data, and response encryption preference.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`SccEnrollRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Account` | [`Account`](../../doc/models/account.md) | Optional | Represents a Green Dot account, including identifiers, product and status information, account holders, purses, eligibility, and related metadata.<br>This class is used to provide a comprehensive view of an account's state, configuration, and associated entities for account management, transfer, and reporting operations. |
| `Scc` | [`SccCreationData`](../../doc/models/scc-creation-data.md) | Optional | Represents the data required to create a Secure Credit Card (SCC) account,<br>including income, expense, and associated DDA account information.<br>Used during SCC enrollment to determine eligibility and credit line. |

## Example (as JSON)

```json
{
  "account": {
    "accountIdentifier": "accountIdentifier2",
    "accountReferenceNumber": "accountReferenceNumber2",
    "productCode": "productCode2",
    "productTierKey": 122,
    "cipLevel": "cipLevel8"
  },
  "scc": {
    "income": 131.04,
    "incomeFrequency": "incomeFrequency4",
    "expense": 137.38,
    "expenseFrequency": "expenseFrequency8",
    "ddaAccountIdentifier": "00001316-0000-0000-0000-000000000000"
  }
}
```

