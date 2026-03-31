
# Get Bank Eligibility Response Error Exception

Represents the response returned when checking the eligibility and supported features of a bank based on its routing number.
Contains information about the bank's supported features, such as RTP (Real-Time Payments) and ACH (Automated Clearing House) capabilities.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetBankEligibilityResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BankFeatures` | [`BankFeatures`](../../doc/models/bank-features.md) | Optional | Represents the set of payment features supported by a bank.<br>Indicates whether the bank supports Real-Time Payments (RTP) and Automated Clearing House (ACH) transactions.<br>Used to determine the types of payment operations that can be performed with the bank in eligibility and transfer scenarios. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "bankFeatures": {
    "rtp": "rtp6",
    "ach": "ach0"
  },
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    },
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    },
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

