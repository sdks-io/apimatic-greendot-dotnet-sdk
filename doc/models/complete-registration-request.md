
# Complete Registration Request

Represents a request to complete the registration or upgrade of a payment instrument for an account.

## Structure

`CompleteRegistrationRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | Unique identifier for the account to which the payment instrument will be registered. |
| `UserIdentifier` | `string` | Optional | Unique identifier for the user associated with the payment instrument. |
| `ProductMaterialType` | `string` | Optional | The material type of the product to be issued (e.g., "plastic", "virtual"). |
| `RequestPhysicalCardFlag` | `bool?` | Optional | Indicates whether a physical card should be issued as part of the registration process. |
| `UpgradeFlag` | `bool?` | Optional | Indicates whether the registration is an upgrade flow. |
| `RequestTempCardOnly` | `bool?` | Optional | For retail card, when RequestTempCardOnly=true, then only order temp card |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier6",
  "userIdentifier": "userIdentifier2",
  "productMaterialType": "productMaterialType8",
  "requestPhysicalCardFlag": false,
  "upgradeFlag": false
}
```

