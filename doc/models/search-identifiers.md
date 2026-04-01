
# Search Identifiers

Base Model

## Structure

`SearchIdentifiers`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `searchIdentifiers` | `?(string[])` | Optional | Search Identifiers used to look up assets<br><br>**Constraints**: *Maximum Items*: `100` | getSearchIdentifiers(): ?array | setSearchIdentifiers(?array searchIdentifiers): void |
| `message` | `?string` | Optional | Message<br><br>**Constraints**: *Maximum Length*: `255` | getMessage(): ?string | setMessage(?string message): void |

## Example (as JSON)

```json
{
  "message": "This is a test",
  "searchIdentifiers": [
    "searchIdentifiers6",
    "searchIdentifiers5"
  ]
}
```

