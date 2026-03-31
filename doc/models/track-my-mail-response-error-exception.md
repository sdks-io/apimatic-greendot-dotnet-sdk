
# Track My Mail Response Error Exception

Represents the response containing delivery and tracking information for a mailed payment instrument.

*This model accepts additional fields of type object.*

## Structure

`TrackMyMailResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TrackingNumber` | `string` | Optional | The tracking number provided by the shipping carrier for the mailed payment instrument. |
| `DeliveryMethodCode` | `string` | Optional | The code representing the delivery method (e.g., "STD" for standard, "EXP" for express). |
| `DeliveryMethod` | `string` | Optional | The human-readable name of the delivery method (e.g., "Standard Mail", "Express Delivery"). |
| `DeliveryStatusCode` | `string` | Optional | The code representing the current delivery status (e.g., "IN_TRANSIT", "DELIVERED"). |
| `DeliveryStatus` | `string` | Optional | The human-readable description of the current delivery status. |
| `ShippedDate` | `DateTime?` | Optional | The date and time when the payment instrument was shipped, if available. |
| `EstimatedArrivalDate` | `DateTime?` | Optional | The estimated date when the payment instrument is expected to arrive. |
| `Last4Pan` | `string` | Optional | The last four digits of the payment instrument's PAN (Primary Account Number). |
| `Bin` | `string` | Optional | The Bank Identification Number (BIN) associated with the payment instrument. |
| `CardHolderName` | `string` | Optional | The name of the cardholder as it appears on the payment instrument. |
| `ProductMaterialType` | `string` | Optional | The material type of the product (e.g., "plastic", "virtual"). |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "trackingNumber": "trackingNumber0",
  "deliveryMethodCode": "deliveryMethodCode8",
  "deliveryMethod": "deliveryMethod0",
  "deliveryStatusCode": "deliveryStatusCode0",
  "deliveryStatus": "deliveryStatus4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

