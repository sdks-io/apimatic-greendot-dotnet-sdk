
# Add Interest Rate Change Request

Represents a request to add or change an interest rate for a specific product and program.
Contains details about the interest rate, product, and associated program context.

## Structure

`AddInterestRateChangeRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `InterestRateName` | `string` | Required | The name of the interest rate to be added or changed. |
| `ProductCode` | `string` | Required | The product code for which the interest rate change applies. |
| `AnnualPercentageYield` | `double` | Required | The annual percentage yield (APY) associated with the interest rate. |
| `InterestRate` | `double` | Required | The interest rate value to be set for the product. |

## Example (as JSON)

```json
{
  "interestRateName": "interestRateName2",
  "productCode": "productCode0",
  "annualPercentageYield": 19.9,
  "interestRate": 179.44
}
```

