
# Event Web Hook Poc Request

Represents a request to send webhook event data to a remote endpoint.
Contains the postback URL, headers, and a list of account event information for the webhook payload.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`EventWebHookPocRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PostBackUrl` | `string` | Optional | The URL to which the webhook event data will be posted. |
| `PostBackHeaders` | [`List<StringStringKeyValuePair>`](../../doc/models/string-string-key-value-pair.md) | Optional | A collection of headers to include in the webhook postback request. |
| `Accounts` | [`List<EventInformation>`](../../doc/models/event-information.md) | Optional | The list of account event information to be included in the webhook payload. |

## Example (as JSON)

```json
{
  "postBackUrl": "postBackUrl0",
  "postBackHeaders": [
    {
      "key": "key0",
      "value": "value2"
    },
    {
      "key": "key0",
      "value": "value2"
    },
    {
      "key": "key0",
      "value": "value2"
    }
  ],
  "accounts": [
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
        },
        {
          "eventIdentifier": "0000252e-0000-0000-0000-000000000000",
          "eventType": "eventType0",
          "eventStatus": "eventStatus4",
          "eventDateTime": "2016-03-13T12:52:32.123Z",
          "deliveredDateTime": "2016-03-13T12:52:32.123Z"
        },
        {
          "eventIdentifier": "0000252e-0000-0000-0000-000000000000",
          "eventType": "eventType0",
          "eventStatus": "eventStatus4",
          "eventDateTime": "2016-03-13T12:52:32.123Z",
          "deliveredDateTime": "2016-03-13T12:52:32.123Z"
        }
      ]
    }
  ]
}
```

