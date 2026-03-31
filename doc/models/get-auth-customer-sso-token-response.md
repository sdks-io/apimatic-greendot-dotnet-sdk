
# Get Auth Customer Sso Token Response

Represents the response containing a Single Sign-On (SSO) token for an authenticated customer.

## Structure

`GetAuthCustomerSsoTokenResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Token` | `string` | Optional | The Single Sign-On (SSO) token issued for the authenticated customer. |
| `CustomerId` | `string` | Optional | The unique identifier of the authenticated customer. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "token": "token2",
  "customerId": "customerId2",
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

