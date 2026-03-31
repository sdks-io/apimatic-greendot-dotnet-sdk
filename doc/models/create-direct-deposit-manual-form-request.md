
# Create Direct Deposit Manual Form Request

Represents a request to create a manual direct deposit form.
Contains user and bank account details required to generate the form.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`CreateDirectDepositManualFormRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FullName` | `string` | Optional | The full name of the account holder as it should appear on the form. |
| `AccountNumber` | `string` | Optional | The bank account number to be used for direct deposit. |
| `RoutingNumber` | `string` | Optional | The routing number of the bank for direct deposit. |
| `BankName` | `string` | Optional | The name of the bank where the account is held. |
| `AddressLine1` | `string` | Optional | The first line of the account holder's address. |
| `AddressLine2` | `string` | Optional | The second line of the account holder's address (optional). |

## Example (as JSON)

```json
{
  "fullName": "fullName6",
  "accountNumber": "accountNumber4",
  "routingNumber": "routingNumber8",
  "bankName": "bankName2",
  "addressLine1": "addressLine18"
}
```

