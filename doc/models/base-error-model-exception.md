
# Base Error Model Exception

Base Error Model

*This model accepts additional fields of type array.*

## Structure

`BaseErrorModelException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | `?string` | Optional | Type<br><br>**Constraints**: *Maximum Length*: `100` | getType(): ?string | setType(?string type): void |
| `title` | `?string` | Optional | Title<br><br>**Constraints**: *Maximum Length*: `100` | getTitle(): ?string | setTitle(?string title): void |
| `details` | [`?(ValidationErrorModel[])`](../../doc/models/validation-error-model.md) | Optional | Details<br><br>**Constraints**: *Maximum Items*: `200` | getDetails(): ?array | setDetails(?array details): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "type": "urn:fisglobal:api:error",
  "title": "Unprocessable request",
  "details": [
    {
      "code": 208,
      "field": "field4",
      "message": "message0"
    },
    {
      "code": 208,
      "field": "field4",
      "message": "message0"
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

