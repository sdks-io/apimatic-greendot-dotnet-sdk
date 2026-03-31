
# Transfer Route

Represents the routing details and required data for initiating a transfer operation.
Contains transaction amount, delivery type, source and target endpoints, recurring and verification details, and ACH-specific flags.
Used to define and process the flow of funds between accounts or external endpoints, supporting ACH, purse-to-purse, and partner-to-account transfers.

## Structure

`TransferRoute`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransactionAmount` | `double?` | Optional | The amount to be transferred in the transaction. |
| `DeliveryType` | `string` | Optional | The delivery type for the transfer (e.g., standard, expedited), as a string code. |
| `SourceTransferEndpoint` | [`EndPoint`](../../doc/models/end-point.md) | Optional | Represents the endpoint details for a transfer operation.<br>Contains the type of transfer endpoint (such as account, purse, or program funding source) and, if applicable, the account identifier.<br>Used to specify the source or destination in transfer workflows, except for ACH transfers with a bank account type. |
| `TargetTransferEndpoint` | [`AchEndPoint`](../../doc/models/ach-end-point.md) | Optional | Represents the ACH (Automated Clearing House) endpoint details required for ACH-based transfers.<br>Contains encrypted or plain bank account information and a reference identifier for the bank account.<br>Used to securely provide all necessary details for initiating or processing ACH transfers, supporting both encrypted and plain data flows. |
| `RecurringType` | `string` | Optional | The type of recurring transfer, if applicable (e.g., "Monthly", "Weekly"). |
| `BankAccountVerificationMethod` | `string` | Optional | The method used to verify the bank account (e.g., "Instant", "MicroDeposit"). |
| `BankAccountVerificationDate` | `string` | Optional | The date when the bank account was verified, if applicable. |
| `BankAccountAuthorizationDate` | `string` | Optional | The date when the bank account was authorized for transfers, if applicable. |
| `BusinessThirdPartyAch` | `bool?` | Optional | Indicates whether the transfer is a business third-party ACH transaction. |

## Example (as JSON)

```json
{
  "transactionAmount": 161.82,
  "deliveryType": "deliveryType4",
  "sourceTransferEndpoint": {
    "transferEndpointType": "transferEndpointType8",
    "accountIdentifier": "accountIdentifier6"
  },
  "targetTransferEndpoint": {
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
  },
  "recurringType": "recurringType4"
}
```

