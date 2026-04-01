
# Assets

Assets

## Structure

`Assets`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `assets` | [`?(Asset[])`](../../doc/models/asset.md) | Optional | Asset list<br><br>**Constraints**: *Maximum Items*: `100` | getAssets(): ?array | setAssets(?array assets): void |
| `message` | `?string` | Optional | Message<br><br>**Constraints**: *Maximum Length*: `255` | getMessage(): ?string | setMessage(?string message): void |

## Example (as JSON)

```json
{
  "message": "This is a test",
  "assets": [
    {
      "assetId": 218,
      "issuerBorrowerId": 234,
      "issuerBorrowerName": "issuerBorrowerName4",
      "issuerCusip": "issuerCusip2",
      "issuerBloombergTicker": "issuerBloombergTicker2"
    },
    {
      "assetId": 218,
      "issuerBorrowerId": 234,
      "issuerBorrowerName": "issuerBorrowerName4",
      "issuerCusip": "issuerCusip2",
      "issuerBloombergTicker": "issuerBloombergTicker2"
    },
    {
      "assetId": 218,
      "issuerBorrowerId": 234,
      "issuerBorrowerName": "issuerBorrowerName4",
      "issuerCusip": "issuerCusip2",
      "issuerBloombergTicker": "issuerBloombergTicker2"
    }
  ]
}
```

