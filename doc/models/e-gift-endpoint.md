
# E Gift Endpoint

Represents the endpoint information for the eGift recipient, including type and contact details.

## Structure

`EGiftEndpoint`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EndpointType` | `string` | Optional | Gets or sets the type of endpoint (e.g., "Email", "Phone", "Account"). |
| `AccountIdentifier` | `string` | Optional | Gets or sets the account identifier for the recipient, if applicable. |
| `Email` | `string` | Optional | Gets or sets the email address of the recipient, if applicable. |
| `Phone` | `string` | Optional | Gets or sets the phone number of the recipient, if applicable. |

## Example (as JSON)

```json
{
  "endpointType": "endpointType2",
  "accountIdentifier": "accountIdentifier6",
  "email": "email2",
  "phone": "phone6"
}
```

