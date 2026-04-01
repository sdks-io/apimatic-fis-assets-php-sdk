
# Asset Delete Request

Delete Asset Request

## Structure

`AssetDeleteRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `requestId` | `int` | Required | Request ID<br><br>**Constraints**: `>= 1`, `<= 2147483647` | getRequestId(): int | setRequestId(int requestId): void |
| `comments` | `?string` | Optional | Comments<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `1000` | getComments(): ?string | setComments(?string comments): void |

## Example (as JSON)

```json
{
  "requestId": 12345,
  "comments": "This is a test."
}
```

