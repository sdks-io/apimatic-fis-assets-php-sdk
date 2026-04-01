
# Code Asset Type List

Code Asset Type List

## Structure

`CodeAssetTypeList`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `codeType` | `?string` | Optional | Code type<br><br>**Constraints**: *Maximum Length*: `25` | getCodeType(): ?string | setCodeType(?string codeType): void |
| `codes` | [`?(CodeType[])`](../../doc/models/code-type.md) | Optional | Codes array<br><br>**Constraints**: *Maximum Items*: `500` | getCodes(): ?array | setCodes(?array codes): void |
| `assetTypes` | [`?(AssetType[])`](../../doc/models/asset-type.md) | Optional | Asset type array<br><br>**Constraints**: *Maximum Items*: `500` | getAssetTypes(): ?array | setAssetTypes(?array assetTypes): void |
| `message` | `?string` | Optional | Message<br><br>**Constraints**: *Maximum Length*: `255` | getMessage(): ?string | setMessage(?string message): void |

## Example (as JSON)

```json
{
  "codeType": "ASSET_TYPE",
  "message": "This is a test",
  "codes": [
    {
      "code": "code0",
      "description": "description8"
    },
    {
      "code": "code0",
      "description": "description8"
    }
  ],
  "assetTypes": [
    {
      "assetType": "assetType0",
      "subAssetType": "subAssetType4"
    }
  ]
}
```

