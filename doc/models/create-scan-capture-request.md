
# Create Scan Capture Request

Represents a request to submit Matricula Consular ID images for scan capture verification.
Used to initiate document image processing for identity verification and onboarding, including product context and encrypted identity documentation.

## Structure

`CreateScanCaptureRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Channel` | `string` | Optional | The channel through which the scan capture request was initiated (e.g., "Web", "Mobile").<br>Used to identify the source platform or integration for the request. |
| `ProductCode` | `string` | Optional | The product code associated with the scan capture request (e.g., "CARD", "SAVINGS").<br>Used to scope the scan capture and verification to a specific product or service. |
| `EncryptedIdentityDocumentation` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |

## Example (as JSON)

```json
{
  "channel": "channel4",
  "productCode": "productCode8",
  "encryptedIdentityDocumentation": {
    "version": "version6",
    "ephemeralPublicKey": "ephemeralPublicKey8",
    "publicKeyHash": "publicKeyHash2",
    "data": "data0"
  }
}
```

