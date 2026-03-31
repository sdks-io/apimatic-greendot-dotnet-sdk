
# Update Direct Deposit Switch Attempt Response

Represents the response returned after updating a direct deposit switch attempt.
Contains reference numbers, vendor details, status, and event information.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`UpdateDirectDepositSwitchAttemptResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ReferenceNumber` | `string` | Optional | The unique reference number for the direct deposit switch attempt. |
| `Id` | `string` | Optional | The unique identifier for the switch attempt. |
| `Vendor` | `string` | Optional | The name of the vendor handling the direct deposit switch. |
| `VendorReference` | `string` | Optional | The reference identifier provided by the vendor for this switch attempt. |
| `Amount` | `string` | Optional | The amount associated with the direct deposit switch attempt. |
| `AmountType` | `string` | Optional | The type of amount for the switch attempt. |
| `Status` | `string` | Optional | The current status of the direct deposit switch attempt. |
| `StatusReason` | `string` | Optional | The reason for the current status, if applicable. |
| `LastEventDateUtc` | `DateTime?` | Optional | The UTC date and time of the last event related to this switch attempt. |
| `Depositor` | `string` | Optional | The name of the depositor associated with the switch attempt. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "referenceNumber": "referenceNumber8",
  "id": "id4",
  "vendor": "vendor0",
  "vendorReference": "vendorReference2",
  "amount": "amount4"
}
```

