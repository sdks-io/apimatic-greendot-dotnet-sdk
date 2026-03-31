
# Ach End Point

Represents the ACH (Automated Clearing House) endpoint details required for ACH-based transfers.
Contains encrypted or plain bank account information and a reference identifier for the bank account.
Used to securely provide all necessary details for initiating or processing ACH transfers, supporting both encrypted and plain data flows.

## Structure

`AchEndPoint`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EncryptedBankAccount` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `BankAccount` | [`BankAccount`](../../doc/models/bank-account.md) | Optional | Container for bank account details. |
| `BankAccountReferenceId` | `string` | Optional | Conditional: The reference identifier for the bank account, used to reference a previously stored or verified account.<br>Used if consumed by ACH transfer type. |

## Example (as JSON)

```json
{
  "encryptedBankAccount": {
    "version": "version6",
    "ephemeralPublicKey": "ephemeralPublicKey2",
    "publicKeyHash": "publicKeyHash8",
    "data": "data0"
  },
  "bankAccount": {
    "routingNumber": "routingNumber0",
    "accountNumber": "accountNumber4",
    "bankName": "bankName6",
    "firstName": "firstName6",
    "lastName": "lastName2"
  },
  "bankAccountReferenceId": "bankAccountReferenceId8"
}
```

