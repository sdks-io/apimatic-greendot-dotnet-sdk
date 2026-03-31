
# Care Case Request

Represents a request to create or update a care case.
Contains customer details, question information, contact data, and device context.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`CareCaseRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Subject` | `string` | Optional | The subject or topic of the customer's question or issue. |
| `FirstName` | `string` | Optional | The first name of the user submitting the care case. |
| `LastName` | `string` | Optional | The last name of the user submitting the care case. |
| `CustomerQuestion` | `string` | Optional | The details of the question or issue provided by the customer. |
| `EmailAddress` | `string` | Optional | The email address of the user or customer. |
| `AccountIdentifier` | `string` | Optional | The unique identifier for the account associated with the care case. |
| `PhoneNumbers` | [`Phone`](../../doc/models/phone.md) | Optional | Represents a phone contact, including the phone number and its type.<br>Used for storing and transferring phone contact information in requests and responses. |
| `Device` | [`CaseDevice`](../../doc/models/case-device.md) | Optional | Represents device information for a care case.<br>Used to capture device context when a care case is submitted, including device identifiers, make, version, OS, and OS version. |
| `AccountHolderIdentifier` | `string` | Optional | The unique identifier for the account holder associated with the care case. |

## Example (as JSON)

```json
{
  "subject": "subject0",
  "firstName": "firstName8",
  "lastName": "lastName0",
  "customerQuestion": "customerQuestion0",
  "emailAddress": "emailAddress6"
}
```

