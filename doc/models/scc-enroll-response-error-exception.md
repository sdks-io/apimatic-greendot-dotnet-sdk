
# Scc Enroll Response Error Exception

Represents the response returned after a successful Secure Credit Card (SCC) enrollment operation.
Contains the enrolled account details, including identifiers, status, direct deposit information, purses, account holders, and credit line range.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`SccEnrollResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Account` | [`SccEnrollment`](../../doc/models/scc-enrollment.md) | Optional | Represents the details of a Secure Credit Card (SCC) enrollment, including account identifiers, status, direct deposit information, purses, account holders, and credit line range.<br>Used as part of the SCC enrollment response to provide a comprehensive view of the enrolled account. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "account": {
    "accountIdentifier": "accountIdentifier2",
    "accountReferenceNumber": "accountReferenceNumber2",
    "status": "status2",
    "accountStatusChangedDateTime": "accountStatusChangedDateTime0",
    "statusReasons": [
      "statusReasons0"
    ]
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
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

