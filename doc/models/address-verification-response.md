
# Address Verification Response

Represents the response for address verification, including a list of possible addresses,
validity status, and the match level.

## Structure

`AddressVerificationResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Addresses` | [`List<GenericAddress>`](../../doc/models/generic-address.md) | Optional | Gets or sets the list of possible addresses returned from the verification process. |
| `IsValidAddress` | `bool?` | Optional | Gets or sets a value indicating whether the provided address is valid. |
| `MatchLevel` | `string` | Optional | Gets or sets the level of match for the address verification (e.g., "Exact", "Partial"). |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "addresses": [
    {
      "addressLine1": "addressLine16",
      "addressLine2": "addressLine24",
      "city": "city4",
      "state": "state0",
      "zipCode": "zipCode6"
    }
  ],
  "isValidAddress": false,
  "matchLevel": "matchLevel2",
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    },
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ]
}
```

