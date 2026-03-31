
# Account Data

Represents account-level data for direct deposit switch attempts, including identifiers, client info, and latest switch details.

## Structure

`AccountData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | The unique identifier for the account. |
| `ReferenceNumber` | `string` | Optional | The reference number associated with the account. |
| `Client` | `string` | Optional | The client or partner associated with the account. |
| `LatestSwitch` | [`SwitchAttempt`](../../doc/models/switch-attempt.md) | Optional | Represents the details of a direct deposit switch attempt, including identifiers, vendor information, status, and event history. |
| `SwitchIds` | `List<string>` | Optional | The list of all switch attempt identifiers for the account. |

## Example (as JSON)

```json
{
  "id": "id6",
  "referenceNumber": "referenceNumber0",
  "client": "client4",
  "latestSwitch": {
    "referenceNumber": "referenceNumber6",
    "id": "id2",
    "vendor": "vendor8",
    "vendorReference": "vendorReference0",
    "amount": "amount4"
  },
  "switchIds": [
    "switchIds8"
  ]
}
```

