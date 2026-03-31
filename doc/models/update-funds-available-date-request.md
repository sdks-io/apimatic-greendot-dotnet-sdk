
# Update Funds Available Date Request

Represents a request to update the funds available date for a Mobile Remote Deposit Capture (MRDC) transfer.
This request is used to modify the scheduled funding date of a previously submitted check deposit,
allowing the new date to be set within permitted business rules (e.g., between the current date and the original scheduled date).

## Structure

`UpdateFundsAvailableDateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FundingDate` | `DateTime` | Required | The new date when the deposited funds will become available to the account holder.<br>Must be a valid business date (not a weekend or bank holiday) and within the allowed range for the transfer. |

## Example (as JSON)

```json
{
  "fundingDate": "2016-03-13T12:52:32.123Z"
}
```

