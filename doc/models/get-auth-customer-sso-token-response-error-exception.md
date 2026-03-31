
# Get Auth Customer Sso Token Response Error Exception

Represents the response containing a Single Sign-On (SSO) token for an authenticated customer.

*This model accepts additional fields of type object.*

## Structure

`GetAuthCustomerSsoTokenResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Token` | `string` | Optional | The Single Sign-On (SSO) token issued for the authenticated customer. |
| `CustomerId` | `string` | Optional | The unique identifier of the authenticated customer. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "token": "token8",
  "customerId": "customerId8",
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

