
# Affiliate

Represents an affiliate entity with onboarding status and address information.
Used in API responses to convey affiliate details.

## Structure

`Affiliate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AffiliateName` | `string` | Optional | The name of the affiliate. |
| `AffiliateIdentifier` | `string` | Optional | The unique identifier for the affiliate. |
| `AffiliateOnboardingStatus` | [`AffiliateOnboardingStatus?`](../../doc/models/affiliate-onboarding-status.md) | Optional | The onboarding status of the affiliate. |
| `AddressLine1` | `string` | Optional | The first line of the affiliate's address. |
| `AddressLine2` | `string` | Optional | The second line of the affiliate's address. |
| `City` | `string` | Optional | The city where the affiliate is located. |
| `State` | `string` | Optional | The state where the affiliate is located. |
| `ZipCode` | `string` | Optional | The ZIP code of the affiliate's address. |
| `ProgramCode` | `string` | Optional | The program code associated with the affiliate. |

## Example (as JSON)

```json
{
  "affiliateName": "affiliateName2",
  "affiliateIdentifier": "affiliateIdentifier8",
  "affiliateOnboardingStatus": "Denied",
  "addressLine1": "addressLine10",
  "addressLine2": "addressLine28"
}
```

