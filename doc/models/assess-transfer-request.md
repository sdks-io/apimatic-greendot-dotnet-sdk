
# Assess Transfer Request

Represents a request to assess the eligibility, risk, and prerequisites for a funds transfer operation.
This request is used to validate and pre-check a transfer before execution, including authorization type, transfer type, routing, and initiator details.
It supports a variety of transfer types (ACH, internal, disbursement, MRDC, etc.) and is typically used for fraud/risk assessment, compliance, and business rule validation.

## Structure

`AssessTransferRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransferAuthorizationType` | [`TransferAuthorizationType?`](../../doc/models/transfer-authorization-type.md) | Optional | The type of authorization being requested for the transfer (e.g., Execute, Hold, Accept, Cancel, Reject, System, Reverse).<br>Determines the intended action for the transfer assessment. |
| `TransferIdentifier` | `string` | Optional | The unique identifier for the transfer. Used for idempotency, tracking, and reference in assessment and subsequent operations. |
| `TransferType` | [`TransferType?`](../../doc/models/transfer-type.md) | Optional | The type of transfer being assessed (e.g., ACH Out, Internal Transfer, Disbursement, MRDC Transfer).<br>Determines the business rules and validations applied during assessment. |
| `Initiator` | `string` | Optional | The identifier of the account or entity initiating the transfer.<br>Typically references the source account or user responsible for the transfer. |
| `TransferRoute` | [`TransferRoute2`](../../doc/models/transfer-route-2.md) | Optional | Represents the routing and endpoint details for a funds transfer operation.<br>Contains information about the transaction amount, description, fee handling, and the source and target endpoints.<br>Used for transfers between accounts, cards, or external endpoints, supporting a variety of transfer types such as A2A, B2C, and partner-initiated transfers. |

## Example (as JSON)

```json
{
  "transferAuthorizationType": "Cancel",
  "transferIdentifier": "transferIdentifier2",
  "transferType": "MrdcTransfer",
  "initiator": "initiator0",
  "transferRoute": {
    "transactionDescription": "transactionDescription4",
    "transactionAmount": 110.68,
    "waiveFee": false,
    "feeDefinitionOverride": {
      "fixedFeeAmount": 122.64,
      "percentageFeeAmount": 80.02,
      "minFeeAmount": 62.9,
      "maxFeeAmount": 222.26
    },
    "sourceTransferEndpoint": {
      "transferEndPointType": "transferEndPointType6",
      "identifier": "identifier8",
      "currency": "currency4",
      "encryptedCardData": {
        "version": "version8",
        "ephemeralPublicKey": "ephemeralPublicKey0",
        "publicKeyHash": "publicKeyHash4",
        "data": "data2"
      },
      "encryptedBankAccount": {
        "version": "version6",
        "ephemeralPublicKey": "ephemeralPublicKey2",
        "publicKeyHash": "publicKeyHash8",
        "data": "data0"
      }
    }
  }
}
```

