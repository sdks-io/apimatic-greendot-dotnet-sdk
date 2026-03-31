
# Assess Transfer Response Error Exception

Represents the response returned after assessing a funds transfer request.
Provides information about account holders, available balance, applicable limits, fees, prerequisites, and the net amount for the transfer.
Used to determine eligibility, compliance, and cost before executing a transfer.

*This model accepts additional fields of type object.*

## Structure

`AssessTransferResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountHolders` | [`List<AccountHolderAssess>`](../../doc/models/account-holder-assess.md) | Optional | A list of account holders involved in the transfer assessment.<br>Each entry includes identifiers and KYC (Know Your Customer) gate status for eligibility checks. |
| `AvailableBalance` | `double?` | Optional | The available balance in the source account at the time of assessment.<br>Used to determine if sufficient funds are present to complete the transfer. |
| `Limits` | [`List<Limit>`](../../doc/models/limit.md) | Optional | A list of limits applicable to the transfer, such as daily, monthly, or per-transaction limits.<br>Each limit includes type, frequency, minimum/maximum amounts, and remaining allowance. |
| `Fees` | [`List<AssessTransferFee>`](../../doc/models/assess-transfer-fee.md) | Optional | A list of fees that will be applied to the transfer, including type, frequency, and amount. |
| `Prerequisites` | `List<string>` | Optional | A list of prerequisite conditions that must be met before the transfer can proceed.<br>If any prerequisites are returned, the customer must fulfill them to be eligible for the transfer. |
| `NetAmount` | `double?` | Optional | The net amount that will be transferred after deducting all applicable fees. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "accountHolders": [
    {
      "accountIdentifier": "accountIdentifier4",
      "userIdentifier": "userIdentifier4",
      "pendingkycGate": "pendingkycGate4"
    },
    {
      "accountIdentifier": "accountIdentifier4",
      "userIdentifier": "userIdentifier4",
      "pendingkycGate": "pendingkycGate4"
    },
    {
      "accountIdentifier": "accountIdentifier4",
      "userIdentifier": "userIdentifier4",
      "pendingkycGate": "pendingkycGate4"
    }
  ],
  "availableBalance": 255.72,
  "limits": [
    {
      "type": "type2",
      "frequency": "frequency4",
      "minimumAmount": 214.3,
      "maximumAmount": 97.48,
      "amountRemaining": 241.38
    }
  ],
  "fees": [
    {
      "type": "type0",
      "frequency": "frequency4",
      "amount": 54.88
    },
    {
      "type": "type0",
      "frequency": "frequency4",
      "amount": 54.88
    }
  ],
  "prerequisites": [
    "prerequisites7",
    "prerequisites8",
    "prerequisites9"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

