
# Switch Attempt

Represents the details of a direct deposit switch attempt, including identifiers, vendor information, status, and event history.

## Structure

`SwitchAttempt`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ReferenceNumber` | `string` | Optional | The unique reference number for the switch attempt. |
| `Id` | `string` | Optional | The unique identifier for the switch attempt. |
| `Vendor` | `string` | Optional | The name of the vendor handling the direct deposit switch. |
| `VendorReference` | `string` | Optional | The reference identifier provided by the vendor for this switch attempt. |
| `Amount` | `string` | Optional | The amount associated with the switch attempt. |
| `AmountType` | `string` | Optional | The type of amount (e.g., "fixed", "percentage") for the switch attempt. |
| `Status` | `string` | Optional | The current status of the switch attempt (e.g., "Pending", "Completed", "Failed"). |
| `StatusReason` | `string` | Optional | The reason for the current status, if applicable. |
| `LastEventDateUtc` | `DateTime?` | Optional | The UTC date and time of the last event related to this switch attempt. |
| `Depositor` | `string` | Optional | The name of the depositor associated with the switch attempt. |
| `EventIds` | `List<string>` | Optional | The list of event identifiers associated with this switch attempt. |

## Example (as JSON)

```json
{
  "referenceNumber": "referenceNumber8",
  "id": "id4",
  "vendor": "vendor0",
  "vendorReference": "vendorReference2",
  "amount": "amount6"
}
```

