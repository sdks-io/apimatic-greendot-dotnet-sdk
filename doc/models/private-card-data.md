
# Private Card Data

Represents sensitive card data associated with a payment instrument.
Contains the primary account number (PAN), card verification value (CVV), and expiration details.
Used to securely store and transmit card information for payment processing, typically in encrypted or restricted contexts.

## Structure

`PrivateCardData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Pan` | `string` | Optional | The primary account number (PAN) of the card, typically a 16-digit number. |
| `Cvv` | `string` | Optional | Card Verification Value (CVV) of the card. |
| `Expiration` | [`Expiration`](../../doc/models/expiration.md) | Optional | Container for expiration details |

## Example (as JSON)

```json
{
  "pan": "pan8",
  "cvv": "cvv4",
  "expiration": {
    "month": "month6",
    "year": "year8"
  }
}
```

