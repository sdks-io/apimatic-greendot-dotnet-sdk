
# Business Info Data Model

Represents business information details for a business account.

## Structure

`BusinessInfoDataModel`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BusinessName` | `string` | Optional | The business's display name. |
| `BusinessIndustryCode` | `string` | Optional | The code representing the business's industry. |
| `IncorporatedState` | `string` | Optional | The state in which the business is incorporated. |
| `StartDate` | `string` | Optional | The start date of the business (as a string). |
| `Last4TaxId` | `string` | Optional | The last 4 digits of the business's tax ID. |
| `CompanyProfileTypeCode` | `string` | Optional | The code representing the business's company profile type. |
| `CompanyProfileRoleCode` | `string` | Optional | The code representing the business's company profile role. |

## Example (as JSON)

```json
{
  "businessName": "businessName2",
  "businessIndustryCode": "businessIndustryCode0",
  "incorporatedState": "incorporatedState0",
  "startDate": "startDate6",
  "last4TaxId": "last4TaxId6"
}
```

