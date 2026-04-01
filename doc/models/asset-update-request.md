
# Asset Update Request

Update Asset Request

## Structure

`AssetUpdateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `requestId` | `int` | Required | Request ID<br><br>**Constraints**: `>= 1`, `<= 2147483647` | getRequestId(): int | setRequestId(int requestId): void |
| `issuerName` | `?string` | Optional | Issuer Name<br><br>**Constraints**: *Maximum Length*: `120` | getIssuerName(): ?string | setIssuerName(?string issuerName): void |
| `facilityName` | `?string` | Optional | Facility Name<br><br>**Constraints**: *Maximum Length*: `100` | getFacilityName(): ?string | setFacilityName(?string facilityName): void |
| `cusIpNumber` | `?string` | Optional | Committee on Uniform Securities Identification Procedures (CUSIP) Number - unique nine-character alphanumeric identifier of stock or bond<br><br>**Constraints**: *Maximum Length*: `9` | getCusIpNumber(): ?string | setCusIpNumber(?string cusIpNumber): void |
| `linNumber` | `?string` | Optional | Loan Identification Number<br><br>**Constraints**: *Maximum Length*: `13` | getLinNumber(): ?string | setLinNumber(?string linNumber): void |
| `loanXid` | `?string` | Optional | LoanX ID - Unique identifier of syndicated loan<br><br>**Constraints**: *Maximum Length*: `8` | getLoanXid(): ?string | setLoanXid(?string loanXid): void |
| `globalCommitment` | `?float` | Optional | Global Commitment Amount<br><br>**Constraints**: `>= 1`, `<= 7.922816251426434E+28` | getGlobalCommitment(): ?float | setGlobalCommitment(?float globalCommitment): void |
| `spreadType` | `?string` | Optional | Spread Type<br><br>**Constraints**: *Maximum Length*: `15` | getSpreadType(): ?string | setSpreadType(?string spreadType): void |
| `spread` | `?float` | Optional | Spread Value<br><br>**Constraints**: `>= 0`, `<= 1000` | getSpread(): ?float | setSpread(?float spread): void |
| `maturityDate` | `?DateTime` | Optional | Maturity Date | getMaturityDate(): ?\DateTime | setMaturityDate(?\DateTime maturityDate): void |
| `marketTradeType` | `?string` | Optional | Market Trade Type<br><br>**Constraints**: *Maximum Length*: `4` | getMarketTradeType(): ?string | setMarketTradeType(?string marketTradeType): void |
| `privateFacility` | `?bool` | Optional | Private Facility Indicator | getPrivateFacility(): ?bool | setPrivateFacility(?bool privateFacility): void |
| `comments` | `?string` | Optional | Additional Comments<br><br>**Constraints**: *Maximum Length*: `1000` | getComments(): ?string | setComments(?string comments): void |
| `priority` | `?string` | Optional | Priority Level<br><br>**Constraints**: *Maximum Length*: `10` | getPriority(): ?string | setPriority(?string priority): void |

## Example (as JSON)

```json
{
  "requestId": 12345,
  "issuerName": "1-800 Contacts",
  "facilityName": "Term Loan A",
  "cusIpNumber": "123AB45C",
  "linNumber": "123AB45C",
  "loanXid": "123AB45C",
  "globalCommitment": 10000000,
  "spreadType": "LIBOR",
  "spread": 0.14,
  "maturityDate": "2025-05-22",
  "marketTradeType": "PRI",
  "privateFacility": false,
  "comments": "This is a test.",
  "priority": "Normal"
}
```

