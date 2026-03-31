
# Get Customer Enrollment Response

Represents the response containing customer enrollment status information.

## Structure

`GetCustomerEnrollmentResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EnrollmentStatusCode` | `int?` | Optional | The numeric enrollment status code for the customer. |
| `EnrollmentStatus` | [`EnrollmentStatus?`](../../doc/models/enrollment-status.md) | Optional | The enrollment status as an enumerated value. |
| `CustomerId` | `string` | Optional | The unique identifier of the customer. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "enrollmentStatusCode": 142,
  "enrollmentStatus": "UserNotEnrolled",
  "customerId": "customerId4",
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

