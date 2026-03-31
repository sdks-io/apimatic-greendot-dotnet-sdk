
# Event Information

Represents event information including the associated account and a collection of business events.

## Structure

`EventInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Account` | [`EventAccount`](../../doc/models/event-account.md) | Optional | Represents an account event containing the account identifier and associated purses. |
| `Events` | [`List<BusinessEvent>`](../../doc/models/business-event.md) | Optional | The collection of business events related to the account. |

## Example (as JSON)

```json
{
  "account": {
    "accountIdentifier": "0000208c-0000-0000-0000-000000000000",
    "purses": [
      {
        "purseIdentifier": "purseIdentifier2",
        "purseType": "purseType0",
        "purseDescription": "purseDescription2",
        "availableBalance": 134.24,
        "ledgerBalance": 70.12
      }
    ]
  },
  "events": [
    {
      "eventIdentifier": "0000252e-0000-0000-0000-000000000000",
      "eventType": "eventType0",
      "eventStatus": "eventStatus4",
      "eventDateTime": "2016-03-13T12:52:32.123Z",
      "deliveredDateTime": "2016-03-13T12:52:32.123Z"
    }
  ]
}
```

