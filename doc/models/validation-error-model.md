
# Validation Error Model

Validation Error Model

## Structure

`ValidationErrorModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `code` | `?int` | Optional | Code<br><br>**Constraints**: `>= 1`, `<= 2147483647` | getCode(): ?int | setCode(?int code): void |
| `field` | `?string` | Optional | Field<br><br>**Constraints**: *Maximum Length*: `100` | getField(): ?string | setField(?string field): void |
| `message` | `?string` | Optional | Message<br><br>**Constraints**: *Maximum Length*: `255` | getMessage(): ?string | setMessage(?string message): void |

## Example (as JSON)

```json
{
  "code": 1001,
  "field": "FieldA",
  "message": "This field is required."
}
```

