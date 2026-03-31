
# Account Holder

Represents an account holder associated with an account.
Contains user information and a list of payment instruments linked to the account holder.
Used to provide details about each individual or entity that holds or has access to an account, including their payment methods.

## Structure

`AccountHolder`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentInstruments` | [`List<PaymentInstrument>`](../../doc/models/payment-instrument.md) | Optional | A list of payment instruments (e.g., cards, payment methods) associated with the account holder. |
| `User` | [`User`](../../doc/models/user.md) | Optional | Represents user profile information associated with an account holder.<br>Contains personal details, identity information, account status, and KYC (Know Your Customer) state data.<br>Used to provide a comprehensive view of the user's identity, preferences, and compliance status within the system. |
| `AccountHolderIdentifier` | `string` | Optional | The unique identifier for the account holder. |

## Example (as JSON)

```json
{
  "paymentInstruments": [
    {
      "encryptedPrivatePaymentInstrumentData": {
        "version": "version4",
        "ephemeralPublicKey": "ephemeralPublicKey4",
        "publicKeyHash": "publicKeyHash0",
        "data": "data8"
      },
      "privatePaymentInstrumentData": {
        "pan": "pan8",
        "cvv": "cvv4",
        "expiration": {
          "month": "month6",
          "year": "year8"
        }
      },
      "paymentIdentifier": "paymentIdentifier4",
      "paymentInstrumentIdentifier": "paymentInstrumentIdentifier6",
      "paymentInstrumentType": "paymentInstrumentType6"
    }
  ],
  "user": {
    "firstName": "firstName4",
    "lastName": "lastName4",
    "dobStatus": "dobStatus2",
    "last4Identity": "last4Identity0",
    "identityType": "identityType4"
  },
  "accountHolderIdentifier": "accountHolderIdentifier6"
}
```

