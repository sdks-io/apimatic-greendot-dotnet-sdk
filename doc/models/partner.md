
# Partner

Partner – Represents an eCash partner (retailer) available for cash transactions.
Used to provide partner details such as unique identifier, display name, and face fee in eCash partner-related responses.

## Structure

`Partner`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PartnerId` | `string` | Optional | The unique identifier of the eCash partner (retailer). |
| `PartnerName` | `string` | Optional | The display name of the eCash partner (retailer). |
| `FaceFee` | `string` | Optional | The face fee (as a string, e.g., "3.95") associated with transactions at this partner. |

## Example (as JSON)

```json
{
  "partnerId": "partnerId2",
  "partnerName": "partnerName8",
  "faceFee": "faceFee2"
}
```

