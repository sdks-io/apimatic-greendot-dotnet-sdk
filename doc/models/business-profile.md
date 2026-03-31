
# Business Profile

Represents a business profile entity used for updating business account information.
Contains business identity, address, contact, and industry details.

## Structure

`BusinessProfile`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BusinessType` | `string` | Optional | The type of business or consumer profile (e.g., "LLC", "Corporation", "Sole Proprietor"). |
| `BusinessName` | `string` | Optional | The business's display name. |
| `BusinessLegalName` | `string` | Optional | The legal name of the business entity. |
| `BusinessEmbossedName` | `string` | Optional | The name to be embossed on business cards, if applicable. |
| `BusinessAddressLine1` | `string` | Optional | The first line of the business address. |
| `BusinessAddressLine2` | `string` | Optional | The second line of the business address (optional). |
| `BusinessCity` | `string` | Optional | The city where the business is located. |
| `BusinessState` | `string` | Optional | The state or province where the business is located. |
| `BusinessZipCode` | `string` | Optional | The ZIP or postal code for the business address. |
| `BusinessCountryCode` | `string` | Optional | The country code for the business address (e.g., "US"). |
| `BusinessEmailAddress` | `string` | Optional | The business's email address. |
| `BusinessPhoneNumber` | `string` | Optional | The business's phone number. |
| `BusinessTaxId` | `string` | Optional | The business's tax identification number (e.g., EIN). |
| `AvgMonthlyProcessingVolume` | `string` | Optional | The average monthly processing volume for the business (e.g., in USD). |
| `BusinessIndustry` | `string` | Optional | The industry in which the business operates (e.g., "Retail", "Healthcare"). |
| `Url` | `string` | Optional | The business's website URL. |

## Example (as JSON)

```json
{
  "businessType": "businessType8",
  "businessName": "businessName2",
  "businessLegalName": "businessLegalName8",
  "businessEmbossedName": "businessEmbossedName2",
  "businessAddressLine1": "businessAddressLine10"
}
```

