
# Get Fee Info by Product Code and Fee Type Key Response Error Exception

Represents the response returned after retrieving fee information by product code and fee type key.
Contains a list of fee information details.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetFeeInfoByProductCodeAndFeeTypeKeyResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FeeInfos` | [`List<FeeInfo>`](../../doc/models/fee-info.md) | Optional | The list of fee information details.<br>Each Gd.Bos.DataTransfer.Response.ResponseObjects.FeeInfo includes user type, fee group, fee type, amount, frequency, charge/waive counts, and guest fee details. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "feeInfos": [
    {
      "targetUserType": "targetUserType2",
      "feeGroup": "feeGroup8",
      "feeGroupCode": "feeGroupCode8",
      "feeTypeKey": 18,
      "feeType": "feeType0"
    },
    {
      "targetUserType": "targetUserType2",
      "feeGroup": "feeGroup8",
      "feeGroupCode": "feeGroupCode8",
      "feeTypeKey": 18,
      "feeType": "feeType0"
    },
    {
      "targetUserType": "targetUserType2",
      "feeGroup": "feeGroup8",
      "feeGroupCode": "feeGroupCode8",
      "feeTypeKey": 18,
      "feeType": "feeType0"
    }
  ],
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

