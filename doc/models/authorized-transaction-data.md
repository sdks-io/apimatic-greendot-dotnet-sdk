
# Authorized Transaction Data

Represents additional authorization data for a transaction.

## Structure

`AuthorizedTransactionData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AuthStatusIndicator` | `string` | Optional | Indicator of the authorization status for the transaction. |
| `AuthorizationResponseCode` | `string` | Optional | The response code returned by the issuer or network for the authorization request. |
| `HoldExpirationDate` | `string` | Optional | The date and time when the authorization hold will expire. |
| `DeclineReason` | `string` | Optional | The reason for decline if the authorization was not approved. |

## Example (as JSON)

```json
{
  "authStatusIndicator": "authStatusIndicator4",
  "authorizationResponseCode": "authorizationResponseCode8",
  "holdExpirationDate": "holdExpirationDate2",
  "declineReason": "declineReason0"
}
```

