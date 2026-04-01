
# Asset Request Status

Asset Request Status

## Structure

`AssetRequestStatus`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `?string` | Optional | Status of the asset request<br><br>**Constraints**: *Maximum Length*: `10` | getStatus(): ?string | setStatus(?string status): void |
| `assetId` | `?int` | Optional | ID of the associated asset<br><br>**Constraints**: `>= 0`, `<= 2147483647` | getAssetId(): ?int | setAssetId(?int assetId): void |
| `comments` | `?string` | Optional | Comments related to the asset request<br><br>**Constraints**: *Maximum Length*: `1000` | getComments(): ?string | setComments(?string comments): void |
| `issuerId` | `?int` | Optional | ID of the issuer<br><br>**Constraints**: `>= 0`, `<= 2147483647` | getIssuerId(): ?int | setIssuerId(?int issuerId): void |
| `requestId` | `?int` | Optional | ID of the asset request (ignored in XML serialization)<br><br>**Constraints**: `>= 0`, `<= 2147483647` | getRequestId(): ?int | setRequestId(?int requestId): void |
| `message` | `?string` | Optional | Message<br><br>**Constraints**: *Maximum Length*: `255` | getMessage(): ?string | setMessage(?string message): void |

## Example (as JSON)

```json
{
  "status": "Pending",
  "assetId": 12345,
  "comments": "This is a test.",
  "issuerId": 123244,
  "requestId": 123244,
  "message": "This is a test"
}
```

