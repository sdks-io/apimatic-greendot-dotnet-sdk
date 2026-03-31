
# Generate Verifications Request

Represents a request to generate verification events for a specified account and contact.
Contains all necessary information to initiate verification, including account details, contact information, event type, and product context.
Used to trigger verification workflows such as email, SMS, or other communication types for identity or product validation.

## Structure

`GenerateVerificationsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier for the account to be verified. |
| `VerificationEventType` | `string` | Optional | The type of verification event to generate (e.g., registration, password reset). |
| `ContactType` | `string` | Optional | The type of contact to use for verification (e.g., email, phone). |
| `CommunicationType` | `string` | Optional | The communication channel to use for verification (e.g., SMS, email). |
| `ContactHandle` | `string` | Optional | The handle or address of the contact (e.g., email address, phone number). |
| `FirstName` | `string` | Optional | The first name of the contact person. |
| `LastName` | `string` | Optional | The last name of the contact person. |
| `ProductCode` | `string` | Optional | The product code associated with the verification request. |
| `RetailCardIdentifier` | `string` | Optional | The retail card identifier, used as a legacy NEC temporary card reference number. |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier8",
  "verificationEventType": "verificationEventType8",
  "contactType": "contactType8",
  "communicationType": "communicationType4",
  "contactHandle": "contactHandle8"
}
```

