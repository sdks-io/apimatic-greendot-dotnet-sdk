
# Recipient

Recipient – Represents the recipient of an eCash transaction.
Used to provide recipient details such as phone number, first name, and last name for barcode generation and eCash operations.

## Structure

`Recipient`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Phonenumber` | `string` | Optional | The recipient's phone number, used for notification or identification. |
| `Firstname` | `string` | Optional | The recipient's first name. |
| `Lastname` | `string` | Optional | The recipient's last name. |

## Example (as JSON)

```json
{
  "phonenumber": "phonenumber8",
  "firstname": "firstname8",
  "lastname": "lastname4"
}
```

