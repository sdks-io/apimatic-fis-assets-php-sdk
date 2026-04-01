
# Asset Look Up

Asset Look up model

## Structure

`AssetLookUp`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `searchIdentifier` | `?string` | Required | Search Identifier<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `1000` | getSearchIdentifier(): ?string | setSearchIdentifier(?string searchIdentifier): void |
| `searchValue` | `?string` | Required | Search Value<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `2147483647` | getSearchValue(): ?string | setSearchValue(?string searchValue): void |
| `pageNumber` | `int` | Required | Page Number for pagination<br><br>**Constraints**: `>= 1`, `<= 2147483647` | getPageNumber(): int | setPageNumber(int pageNumber): void |
| `asOfDate` | `?DateTime` | Optional | As of Date for filtering results | getAsOfDate(): ?\DateTime | setAsOfDate(?\DateTime asOfDate): void |
| `assetType` | `?string` | Optional | Type of the Asset<br><br>**Constraints**: *Maximum Length*: `1000` | getAssetType(): ?string | setAssetType(?string assetType): void |
| `subAssetType` | `?string` | Optional | Subtype of the Asset<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `100` | getSubAssetType(): ?string | setSubAssetType(?string subAssetType): void |

## Example (as JSON)

```json
{
  "searchIdentifier": "CUSIP Number",
  "searchValue": "12345ABC",
  "pageNumber": 1,
  "asOfDate": "2025-05-25",
  "assetType": "Facility",
  "subAssetType": "Term Loan"
}
```

