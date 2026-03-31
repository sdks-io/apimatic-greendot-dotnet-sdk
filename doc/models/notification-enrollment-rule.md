
# Notification Enrollment Rule

Represents a rule for notification enrollment, defining conditions and attributes that control when and how notifications are sent.
Used to customize notification delivery based on specific account attributes, values, and business logic.

## Structure

`NotificationEnrollmentRule`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AttributeKey` | `int?` | Optional | The key representing the attribute to evaluate for the rule (e.g., account status, transaction type).<br>Used to identify which account or event attribute the rule applies to. |
| `AttributeValue` | `string` | Optional | The value of the attribute to match for the rule (e.g., "active", "deposit").<br>Used to specify the expected value for the attribute in order for the rule to trigger. |
| `Condition` | `string` | Optional | The condition to apply for the rule (e.g., "equals", "greaterThan", "contains").<br>Determines how the attribute and value are compared to trigger notification delivery. |
| `IsActive` | `bool?` | Optional | Indicates whether this rule is currently active.<br>If true, the rule will be evaluated for notification delivery; if false, the rule is ignored. |

## Example (as JSON)

```json
{
  "attributeKey": 238,
  "attributeValue": "attributeValue8",
  "condition": "condition0",
  "isActive": false
}
```

