
# Asset Look Up Result

Asset Lookup Result

## Structure

`AssetLookUpResult`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `totalCount` | `?int` | Optional | Total count of assets available.<br><br>**Constraints**: `>= 0`, `<= 2147483647` | getTotalCount(): ?int | setTotalCount(?int totalCount): void |
| `itemsPerPage` | `?int` | Optional | Number of items displayed per page.<br><br>**Constraints**: `>= 0`, `<= 100` | getItemsPerPage(): ?int | setItemsPerPage(?int itemsPerPage): void |
| `totalPages` | `?int` | Optional | Total number of pages available.<br><br>**Constraints**: `>= 0`, `<= 2147483647` | getTotalPages(): ?int | setTotalPages(?int totalPages): void |
| `pageNumber` | `?int` | Optional | Current page number.<br><br>**Constraints**: `>= 0`, `<= 2147483647` | getPageNumber(): ?int | setPageNumber(?int pageNumber): void |
| `countOnPage` | `?int` | Optional | Number of assets on the current page.<br><br>**Constraints**: `>= 0`, `<= 2147483647` | getCountOnPage(): ?int | setCountOnPage(?int countOnPage): void |
| `assets` | [`?(Asset[])`](../../doc/models/asset.md) | Optional | Asset list<br><br>**Constraints**: *Maximum Items*: `100` | getAssets(): ?array | setAssets(?array assets): void |
| `message` | `?string` | Optional | Message<br><br>**Constraints**: *Maximum Length*: `255` | getMessage(): ?string | setMessage(?string message): void |

## Example (as JSON)

```json
{
  "totalCount": 100,
  "itemsPerPage": 30,
  "totalPages": 300,
  "pageNumber": 1,
  "countOnPage": 30,
  "message": "This is a test"
}
```

