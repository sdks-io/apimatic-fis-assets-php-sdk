
# Asset Request Result

Asset Request Result

## Structure

`AssetRequestResult`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `requestId` | `?int` | Optional | Request ID<br><br>**Constraints**: `>= 1`, `<= 2147483647` | getRequestId(): ?int | setRequestId(?int requestId): void |
| `message` | `?string` | Optional | Message<br><br>**Constraints**: *Maximum Length*: `255` | getMessage(): ?string | setMessage(?string message): void |

## Example (as JSON)

```json
{
  "requestId": 123245,
  "message": "This is a test"
}
```

