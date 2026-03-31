
# Scc Balance

Represents the SCC (Secondary Credit Card) balance details for an account.
Contains available credit, total credit, posted balance, and funding status.
Used to provide credit and funding information for SCC-enabled accounts within a partner program.

## Structure

`SccBalance`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AvailableCredit` | `double?` | Optional | The available credit amount for the SCC account.<br>Represents the portion of credit that can be used for transactions. |
| `TotalCredit` | `double?` | Optional | The total credit limit for the SCC account.<br>Represents the maximum credit available to the account. |
| `PostedBalance` | `double?` | Optional | The posted balance for the SCC account.<br>Represents the current balance after all posted transactions. |
| `FundingStatus` | [`FundingStatus?`](../../doc/models/funding-status.md) | Optional | The funding status of the SCC account.<br>Indicates whether the account is funded or not, as defined by Gd.Bos.DataTransfer.Enums.SccFundingStatus. |

## Example (as JSON)

```json
{
  "availableCredit": 121.9,
  "totalCredit": 154.04,
  "postedBalance": 187.32,
  "fundingStatus": "Funded"
}
```

