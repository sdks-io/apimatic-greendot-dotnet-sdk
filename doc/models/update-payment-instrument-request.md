
# Update Payment Instrument Request

## Structure

`UpdatePaymentInstrumentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | - |
| `PaymentInstrumentIdentifier` | `string` | Optional | - |
| `LifeCycleEventType` | `string` | Optional | - |
| `ReplaceReason` | `string` | Optional | - |
| `DateLastUsed` | `string` | Optional | - |
| `DateDiscoveredMissing` | `string` | Optional | - |
| `PoliceNotified` | `bool?` | Optional | - |
| `Notes` | `string` | Optional | - |
| `ProductMaterialType` | `string` | Optional | - |
| `DeliveryMethod` | `string` | Optional | - |
| `CustomCardImageIdentifier` | `string` | Optional | - |
| `WaiveFee` | `bool?` | Optional | - |
| `WaiveOvernightFee` | `bool?` | Optional | - |
| `Source` | `string` | Optional | - |
| `CreateVirtualCard` | `bool?` | Optional | - |
| `CardExternalId` | `string` | Optional | - |
| `OrderEmvCard` | `bool?` | Optional | - |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier6",
  "paymentInstrumentIdentifier": "paymentInstrumentIdentifier2",
  "lifeCycleEventType": "lifeCycleEventType2",
  "replaceReason": "replaceReason4",
  "dateLastUsed": "dateLastUsed8"
}
```

