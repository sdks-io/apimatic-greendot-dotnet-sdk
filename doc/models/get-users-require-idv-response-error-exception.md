
# Get Users Require Idv Response Error Exception

Represents the response returned after retrieving users associated with an account who require identity verification (IDV).
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.
Contains a list of users who need to complete IDV, including their identifiers and basic profile information.
Used to communicate which users on an account must complete identity verification for compliance, onboarding, or risk management processes.

*This model accepts additional fields of type object.*

## Structure

`GetUsersRequireIdvResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Users` | [`List<IdvRequiredUsersModel>`](../../doc/models/idv-required-users-model.md) | Optional | A list of users who require identity verification, each represented by an Gd.Bos.DataTransfer.Response.Business.IDVRequiredUsersModel. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "users": [
    {
      "useridentifier": "useridentifier2",
      "firstname": "firstname4",
      "lastname": "lastname0",
      "isprimaryaccountholder": "isprimaryaccountholder8"
    }
  ],
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

