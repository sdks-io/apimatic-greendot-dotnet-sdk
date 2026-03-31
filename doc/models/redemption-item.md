
# Redemption Item

Represents a single redemption item for cashback rewards, including period, amounts, and status.
Used to provide details about each redeemable or redeemed cashback reward period or transaction.

## Structure

`RedemptionItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CashBackRewardBusinessProcessKey` | `int?` | Optional | The unique key for the cashback reward business process associated with this redemption item. |
| `StartDate` | `DateTime?` | Optional | The start date of the cashback reward period for this item. |
| `EndDate` | `DateTime?` | Optional | The end date of the cashback reward period for this item. |
| `CreditDebit` | `int?` | Optional | Indicates whether the item is a credit or debit (typically 1 for credit, -1 for debit). |
| `CashBackRewardAmount` | `double?` | Optional | The total cashback reward amount for this item. |
| `RedeemableAmount` | `double?` | Optional | The amount available for redemption for this item. |
| `RedeemedAmount` | `double?` | Optional | The amount that has already been redeemed for this item. |
| `RedeemedDate` | `DateTime?` | Optional | The date when the cashback reward was redeemed, if applicable. |
| `ExpirationDate` | `DateTime?` | Optional | The expiration date for redeeming this cashback reward item, if applicable. |

## Example (as JSON)

```json
{
  "cashBackRewardBusinessProcessKey": 164,
  "startDate": "2016-03-13T12:52:32.123Z",
  "endDate": "2016-03-13T12:52:32.123Z",
  "creditDebit": 126,
  "cashBackRewardAmount": 148.62
}
```

