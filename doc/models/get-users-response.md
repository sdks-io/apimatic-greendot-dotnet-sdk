
# Get Users Response

Represents the response containing a list of user profiles.

## Structure

`GetUsersResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Users` | [`List<UserProfile>`](../../doc/models/user-profile.md) | Optional | The list of user profiles returned by the request. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "users": [
    {
      "accountIdentifier": "accountIdentifier8",
      "userIdentifier": "userIdentifier0",
      "peerTransferAcceptPreference": "peerTransferAcceptPreference4",
      "profileData": {
        "firstName": "firstName6",
        "middleName": "middleName6",
        "lastName": "lastName2",
        "addresses": [
          {
            "addressLine1": "addressLine16",
            "addressLine2": "addressLine24",
            "city": "city4",
            "state": "state0",
            "zipCode": "zipCode6"
          }
        ],
        "lastUpdatedDateTime": "lastUpdatedDateTime8"
      },
      "email": {
        "emailAddress": "emailAddress6",
        "isVerified": false,
        "isDefault": false,
        "lastUpdatedDateTime": "lastUpdatedDateTime6"
      }
    }
  ],
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ]
}
```

