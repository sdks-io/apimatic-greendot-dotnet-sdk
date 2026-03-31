
# Verify Pin Response

Represents the response for a PIN verification operation on a payment instrument.

## Structure

`VerifyPinResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IsPinValid` | `bool?` | Optional | Indicates whether the provided PIN is valid for the payment instrument. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "isPinValid": false,
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ]
}
```

