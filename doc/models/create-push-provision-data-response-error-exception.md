
# Create Push Provision Data Response Error Exception

Container for response data from creating push provision data

*This model accepts additional fields of type object.*

## Structure

`CreatePushProvisionDataResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ActivationData` | `string` | Optional | Base 64 encoded provisioning activation data when provisioning request is for Apple |
| `EncryptedPaymentData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `Opc` | `string` | Optional | Opc when provisioning request is for Google |
| `DisplayName` | `string` | Optional | Description of associated product |
| `PaymentNetworkOperator` | `string` | Optional | Identifier for payment network operator (Visa/MasterCard/Discover/QUICPay) |
| `BillingAddress` | [`Address`](../../doc/models/address.md) | Optional | Container for address information, including street, city, state, postal code, and metadata.<br>Used for storing and transferring user or account address details. |
| `PhoneNumber` | [`PhoneNumber`](../../doc/models/phone-number.md) | Optional | Represents a phone number and related metadata for a user.<br>Contains the phone number value, type, verification status, default flag, and last updated timestamp.<br>Used to store and manage user contact information for notifications, authentication, and communication purposes. |
| `Last4Pan` | `string` | Optional | Last four digits of the payment card |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "activationData": "activationData6",
  "encryptedPaymentData": {
    "version": "version4",
    "ephemeralPublicKey": "ephemeralPublicKey6",
    "publicKeyHash": "publicKeyHash0",
    "data": "data8"
  },
  "opc": "opc6",
  "displayName": "displayName6",
  "paymentNetworkOperator": "paymentNetworkOperator8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

