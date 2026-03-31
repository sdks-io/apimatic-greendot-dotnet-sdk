
# Pos Entry Mode

Represents the point-of-sale entry mode details for a payment transaction.
Contains card input, authentication, and terminal capability information.

## Structure

`PosEntryMode`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CardInputCapability` | `string` | Optional | The card input capability of the terminal (e.g., "Chip", "Magstripe", "Contactless"). |
| `CardholderAuthenticationCapability` | `string` | Optional | The cardholder authentication capability of the terminal. |
| `CardCaptureCapability` | `string` | Optional | The card capture capability of the terminal. |
| `OperatingEnvironment` | `string` | Optional | The operating environment of the terminal (e.g., "Attended", "Unattended"). |
| `CardholderPresence` | `string` | Optional | Indicates whether the cardholder is present at the terminal. |
| `CardPresence` | `string` | Optional | Indicates whether the card is present at the terminal. |
| `CardDataInputMode` | `string` | Optional | The card data input mode (e.g., "Manual", "Swipe", "Chip"). |
| `CardholderAuthenticationMethod` | `string` | Optional | The cardholder authentication method used (e.g., "PIN", "Signature"). |
| `CardholderAuthenticationEntity` | `string` | Optional | The entity responsible for cardholder authentication. |
| `CardDataOutputCapability` | `string` | Optional | The card data output capability of the terminal. |
| `TerminalOutputCapability` | `string` | Optional | The terminal output capability (e.g., "Display", "Print"). |
| `PinCaptureCapability` | `string` | Optional | The PIN capture capability of the terminal. |

## Example (as JSON)

```json
{
  "cardInputCapability": "cardInputCapability2",
  "cardholderAuthenticationCapability": "cardholderAuthenticationCapability8",
  "cardCaptureCapability": "cardCaptureCapability0",
  "operatingEnvironment": "operatingEnvironment4",
  "cardholderPresence": "cardholderPresence2"
}
```

