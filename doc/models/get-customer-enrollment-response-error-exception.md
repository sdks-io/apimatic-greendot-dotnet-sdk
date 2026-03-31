
# Get Customer Enrollment Response Error Exception

Represents the response containing customer enrollment status information.

*This model accepts additional fields of type object.*

## Structure

`GetCustomerEnrollmentResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EnrollmentStatusCode` | `int?` | Optional | The numeric enrollment status code for the customer. |
| `EnrollmentStatus` | [`EnrollmentStatus?`](../../doc/models/enrollment-status.md) | Optional | The enrollment status as an enumerated value. |
| `CustomerId` | `string` | Optional | The unique identifier of the customer. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "enrollmentStatusCode": 148,
  "enrollmentStatus": "UserNotEnrolled",
  "customerId": "customerId8",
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
    },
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

