
# Asset

Asset

## Structure

`Asset`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `assetId` | `?int` | Optional | Asset ID<br><br>**Constraints**: `>= 1`, `<= 2147483647` | getAssetId(): ?int | setAssetId(?int assetId): void |
| `issuerBorrowerId` | `?int` | Optional | Issuer Borrower ID<br><br>**Constraints**: `>= 1`, `<= 2147483647` | getIssuerBorrowerId(): ?int | setIssuerBorrowerId(?int issuerBorrowerId): void |
| `issuerBorrowerName` | `?string` | Optional | Issuer Borrower Name<br><br>**Constraints**: *Maximum Length*: `120` | getIssuerBorrowerName(): ?string | setIssuerBorrowerName(?string issuerBorrowerName): void |
| `issuerCusip` | `?string` | Optional | Issuer Committee on Uniform Securities Identification Procedures (CUSIP) Number - unique nine-character alphanumeric identifier of stock or bond<br><br>**Constraints**: *Maximum Length*: `9` | getIssuerCusip(): ?string | setIssuerCusip(?string issuerCusip): void |
| `issuerBloombergTicker` | `?string` | Optional | Issuer Bloomberg Ticker<br><br>**Constraints**: *Maximum Length*: `24` | getIssuerBloombergTicker(): ?string | setIssuerBloombergTicker(?string issuerBloombergTicker): void |
| `assetType` | `?string` | Optional | Asset Type<br><br>**Constraints**: *Maximum Length*: `1000` | getAssetType(): ?string | setAssetType(?string assetType): void |
| `subAssetType` | `?string` | Optional | Sub Asset Type<br><br>**Constraints**: *Maximum Length*: `1000` | getSubAssetType(): ?string | setSubAssetType(?string subAssetType): void |
| `assetName` | `?string` | Optional | Asset Name<br><br>**Constraints**: *Maximum Length*: `100` | getAssetName(): ?string | setAssetName(?string assetName): void |
| `cusip` | `?string` | Optional | Committee on Uniform Securities Identification Procedures (CUSIP) Number - unique nine-character alphanumeric identifier of stock or bond<br><br>**Constraints**: *Maximum Length*: `9` | getCusip(): ?string | setCusip(?string cusip): void |
| `isin` | `?string` | Optional | International Securities Identification Number (ISIN) - unique twelve-character alphanumeric identifier of stock or bond<br><br>**Constraints**: *Maximum Length*: `12` | getIsin(): ?string | setIsin(?string isin): void |
| `lin` | `?string` | Optional | Loan Identification Number<br><br>**Constraints**: *Maximum Length*: `13` | getLin(): ?string | setLin(?string lin): void |
| `loanXId` | `?string` | Optional | LoanX ID - Unique identifier of syndicated loan<br><br>**Constraints**: *Maximum Length*: `8` | getLoanXId(): ?string | setLoanXId(?string loanXId): void |
| `bloombergId` | `?string` | Optional | Bloomberg ID<br><br>**Constraints**: *Maximum Length*: `100` | getBloombergId(): ?string | setBloombergId(?string bloombergId): void |
| `sedolId` | `?string` | Optional | Stock Exchange Daily Official List (SEDOL) ID - seven-character ID code assigned to securities listed on the London Stock Exchange and other UK exchanges<br><br>**Constraints**: *Maximum Length*: `100` | getSedolId(): ?string | setSedolId(?string sedolId): void |
| `securityLevel` | `?string` | Optional | Security Level<br><br>**Constraints**: *Maximum Length*: `4` | getSecurityLevel(): ?string | setSecurityLevel(?string securityLevel): void |
| `securityLevelDescription` | `?string` | Optional | Security Level Description<br><br>**Constraints**: *Maximum Length*: `100` | getSecurityLevelDescription(): ?string | setSecurityLevelDescription(?string securityLevelDescription): void |
| `lienType` | `?string` | Optional | Lien Type<br><br>**Constraints**: *Maximum Length*: `4` | getLienType(): ?string | setLienType(?string lienType): void |
| `lienTypeDescription` | `?string` | Optional | Lien Type Description<br><br>**Constraints**: *Maximum Length*: `100` | getLienTypeDescription(): ?string | setLienTypeDescription(?string lienTypeDescription): void |
| `couponType` | `?string` | Optional | Coupon Type<br><br>**Constraints**: *Maximum Length*: `1` | getCouponType(): ?string | setCouponType(?string couponType): void |
| `couponTypeDescription` | `?string` | Optional | Coupon Type Description<br><br>**Constraints**: *Maximum Length*: `100` | getCouponTypeDescription(): ?string | setCouponTypeDescription(?string couponTypeDescription): void |
| `interestRateType` | `?string` | Optional | Interest Rate Type<br><br>**Constraints**: *Maximum Length*: `1` | getInterestRateType(): ?string | setInterestRateType(?string interestRateType): void |
| `interestRateTypeDescription` | `?string` | Optional | Interest Rate Type Description<br><br>**Constraints**: *Maximum Length*: `100` | getInterestRateTypeDescription(): ?string | setInterestRateTypeDescription(?string interestRateTypeDescription): void |
| `couponIndex` | `?string` | Optional | Coupon Index<br><br>**Constraints**: *Maximum Length*: `2` | getCouponIndex(): ?string | setCouponIndex(?string couponIndex): void |
| `couponIndexDescription` | `?string` | Optional | Coupon Index Description<br><br>**Constraints**: *Maximum Length*: `100` | getCouponIndexDescription(): ?string | setCouponIndexDescription(?string couponIndexDescription): void |
| `effectiveDate` | `?DateTime` | Optional | Effective Date | getEffectiveDate(): ?\DateTime | setEffectiveDate(?\DateTime effectiveDate): void |
| `issueDate` | `?DateTime` | Optional | Issue Date | getIssueDate(): ?\DateTime | setIssueDate(?\DateTime issueDate): void |
| `liborSpread` | `?float` | Optional | London Interbank Offered Rate (LIBOR) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` | getLiborSpread(): ?float | setLiborSpread(?float liborSpread): void |
| `primeSpread` | `?float` | Optional | Prime Spread<br><br>**Constraints**: `>= 0`, `<= 1000` | getPrimeSpread(): ?float | setPrimeSpread(?float primeSpread): void |
| `eurIborSpread` | `?float` | Optional | Euro Interbank Offered Rate (EURIBOR) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` | getEurIborSpread(): ?float | setEurIborSpread(?float eurIborSpread): void |
| `stiborSpread` | `?float` | Optional | Stockholm Interbank Offered Rate (STIBOR) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` | getStiborSpread(): ?float | setStiborSpread(?float stiborSpread): void |
| `fedFundsSpread` | `?float` | Optional | Federal Funds Spread<br><br>**Constraints**: `>= 0`, `<= 1000` | getFedFundsSpread(): ?float | setFedFundsSpread(?float fedFundsSpread): void |
| `sofrSpread` | `?float` | Optional | Secured Overnight Financing Rate (SOFR) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` | getSofrSpread(): ?float | setSofrSpread(?float sofrSpread): void |
| `sonaSpread` | `?float` | Optional | Sterling Overnight Index Average (SONA) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` | getSonaSpread(): ?float | setSonaSpread(?float sonaSpread): void |
| `estrSpread` | `?float` | Optional | Euro Short-Term Rate (ESTR) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` | getEstrSpread(): ?float | setEstrSpread(?float estrSpread): void |
| `tonaSpread` | `?float` | Optional | Tokyo Overnight Average (TONA) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` | getTonaSpread(): ?float | setTonaSpread(?float tonaSpread): void |
| `sarnSpread` | `?float` | Optional | Swiss Average Rate Overnight (SARN) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` | getSarnSpread(): ?float | setSarnSpread(?float sarnSpread): void |
| `bsbySpread` | `?float` | Optional | Bloomberg Short-Term Bank Yield Index (BSBY) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` | getBsbySpread(): ?float | setBsbySpread(?float bsbySpread): void |
| `liborFloor` | `?float` | Optional | London Interbank Offered Rate (LIBOR) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` | getLiborFloor(): ?float | setLiborFloor(?float liborFloor): void |
| `primeFloor` | `?float` | Optional | Prime Floor<br><br>**Constraints**: `>= 0`, `<= 1000` | getPrimeFloor(): ?float | setPrimeFloor(?float primeFloor): void |
| `eurIborFloor` | `?float` | Optional | Euro Interbank Offered Rate (EURIBOR) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` | getEurIborFloor(): ?float | setEurIborFloor(?float eurIborFloor): void |
| `stiborFloor` | `?float` | Optional | Stockholm Interbank Offered Rate (STIBOR) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` | getStiborFloor(): ?float | setStiborFloor(?float stiborFloor): void |
| `fedFundsFloor` | `?float` | Optional | Federal Funds Floor<br><br>**Constraints**: `>= 0`, `<= 1000` | getFedFundsFloor(): ?float | setFedFundsFloor(?float fedFundsFloor): void |
| `sofrFloor` | `?float` | Optional | Secured Overnight Financing Rate (SOFR) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` | getSofrFloor(): ?float | setSofrFloor(?float sofrFloor): void |
| `sonaFloor` | `?float` | Optional | Sterling Overnight Index Average (SONA) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` | getSonaFloor(): ?float | setSonaFloor(?float sonaFloor): void |
| `estrFloor` | `?float` | Optional | Euro Short-Term Rate (ESTR) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` | getEstrFloor(): ?float | setEstrFloor(?float estrFloor): void |
| `tonaFloor` | `?float` | Optional | Tokyo Overnight Average (TONA) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` | getTonaFloor(): ?float | setTonaFloor(?float tonaFloor): void |
| `sarnFloor` | `?float` | Optional | Swiss Average Rate Overnight (SARN) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` | getSarnFloor(): ?float | setSarnFloor(?float sarnFloor): void |
| `bsbyFloor` | `?float` | Optional | Bloomberg Short-Term Bank Yield Index (BSBY) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` | getBsbyFloor(): ?float | setBsbyFloor(?float bsbyFloor): void |
| `sofrCurrentSpreadAdjustment` | `?float` | Optional | Secured Overnight Financing Rate (SOFR) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` | getSofrCurrentSpreadAdjustment(): ?float | setSofrCurrentSpreadAdjustment(?float sofrCurrentSpreadAdjustment): void |
| `sonaCurrentSpreadAdjustment` | `?float` | Optional | Sterling Overnight Index Average (SONA) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` | getSonaCurrentSpreadAdjustment(): ?float | setSonaCurrentSpreadAdjustment(?float sonaCurrentSpreadAdjustment): void |
| `estrCurrentSpreadAdjustment` | `?float` | Optional | Euro Short-Term Rate (ESTR) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` | getEstrCurrentSpreadAdjustment(): ?float | setEstrCurrentSpreadAdjustment(?float estrCurrentSpreadAdjustment): void |
| `tonaCurrentSpreadAdjustment` | `?float` | Optional | Tokyo Overnight Average (TONA) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` | getTonaCurrentSpreadAdjustment(): ?float | setTonaCurrentSpreadAdjustment(?float tonaCurrentSpreadAdjustment): void |
| `sarnCurrentSpreadAdjustment` | `?float` | Optional | Swiss Average Rate Overnight (SARN) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` | getSarnCurrentSpreadAdjustment(): ?float | setSarnCurrentSpreadAdjustment(?float sarnCurrentSpreadAdjustment): void |
| `bsbyCurrentSpreadAdjustment` | `?float` | Optional | Bloomberg Short-Term Bank Yield Index (BSBY) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` | getBsbyCurrentSpreadAdjustment(): ?float | setBsbyCurrentSpreadAdjustment(?float bsbyCurrentSpreadAdjustment): void |
| `currentCoupon` | `?float` | Optional | Current Coupon<br><br>**Constraints**: `>= 0`, `<= 1000` | getCurrentCoupon(): ?float | setCurrentCoupon(?float currentCoupon): void |
| `originalCommitmentAmount` | `?float` | Optional | Original Commitment Amount<br><br>**Constraints**: `>= 0`, `<= 7.922816251426434E+28` | getOriginalCommitmentAmount(): ?float | setOriginalCommitmentAmount(?float originalCommitmentAmount): void |
| `globalCommitmentAmount` | `?float` | Optional | Global Commitment Amount<br><br>**Constraints**: `>= 0`, `<= 7.922816251426434E+28` | getGlobalCommitmentAmount(): ?float | setGlobalCommitmentAmount(?float globalCommitmentAmount): void |
| `globalFundedAmount` | `?float` | Optional | Global Funded Amount<br><br>**Constraints**: `>= 0`, `<= 7.922816251426434E+28` | getGlobalFundedAmount(): ?float | setGlobalFundedAmount(?float globalFundedAmount): void |
| `issuePrice` | `?float` | Optional | Issue Price<br><br>**Constraints**: `>= 0`, `<= 7.922816251426434E+28` | getIssuePrice(): ?float | setIssuePrice(?float issuePrice): void |
| `currency` | `?string` | Optional | Currency<br><br>**Constraints**: *Maximum Length*: `4` | getCurrency(): ?string | setCurrency(?string currency): void |
| `maturityDate` | `?DateTime` | Optional | Maturity Date | getMaturityDate(): ?\DateTime | setMaturityDate(?\DateTime maturityDate): void |
| `assetStatus` | `?string` | Optional | Asset Status<br><br>**Constraints**: *Maximum Length*: `100` | getAssetStatus(): ?string | setAssetStatus(?string assetStatus): void |
| `assetStatusCode` | `?string` | Optional | Asset Status Code<br><br>**Constraints**: *Maximum Length*: `4` | getAssetStatusCode(): ?string | setAssetStatusCode(?string assetStatusCode): void |
| `countryCode` | `?string` | Optional | Country Code<br><br>**Constraints**: *Maximum Length*: `3` | getCountryCode(): ?string | setCountryCode(?string countryCode): void |
| `countryName` | `?string` | Optional | Country Name<br><br>**Constraints**: *Maximum Length*: `60` | getCountryName(): ?string | setCountryName(?string countryName): void |
| `firstPaymentDate` | `?DateTime` | Optional | First Payment Date | getFirstPaymentDate(): ?\DateTime | setFirstPaymentDate(?\DateTime firstPaymentDate): void |
| `interestAccrualBeginDate` | `?DateTime` | Optional | Interest Accrual Begin Date | getInterestAccrualBeginDate(): ?\DateTime | setInterestAccrualBeginDate(?\DateTime interestAccrualBeginDate): void |
| `interestAccrualMethod` | `?string` | Optional | Interest Accrual Method<br><br>**Constraints**: *Maximum Length*: `4` | getInterestAccrualMethod(): ?string | setInterestAccrualMethod(?string interestAccrualMethod): void |
| `interestAccrualMethodDescription` | `?string` | Optional | Interest Accrual Method Description<br><br>**Constraints**: *Maximum Length*: `100` | getInterestAccrualMethodDescription(): ?string | setInterestAccrualMethodDescription(?string interestAccrualMethodDescription): void |
| `interestPaymentPeriod` | `?string` | Optional | Interest Payment Period<br><br>**Constraints**: *Maximum Length*: `4` | getInterestPaymentPeriod(): ?string | setInterestPaymentPeriod(?string interestPaymentPeriod): void |
| `interestPaymentPeriodDescription` | `?string` | Optional | Interest Payment Period Description<br><br>**Constraints**: *Maximum Length*: `100` | getInterestPaymentPeriodDescription(): ?string | setInterestPaymentPeriodDescription(?string interestPaymentPeriodDescription): void |
| `pikAccrualRate` | `?float` | Optional | Payment In Kind (PIK) Accrual Rate<br><br>**Constraints**: `>= 0`, `<= 1000` | getPikAccrualRate(): ?float | setPikAccrualRate(?float pikAccrualRate): void |
| `businessDayRule` | `?string` | Optional | Business Day Rule<br><br>**Constraints**: *Maximum Length*: `4` | getBusinessDayRule(): ?string | setBusinessDayRule(?string businessDayRule): void |
| `businessDayRuleDescription` | `?string` | Optional | Business Day Rule Description<br><br>**Constraints**: *Maximum Length*: `100` | getBusinessDayRuleDescription(): ?string | setBusinessDayRuleDescription(?string businessDayRuleDescription): void |
| `isDefaulted` | `?bool` | Optional | Is Defaulted | getIsDefaulted(): ?bool | setIsDefaulted(?bool isDefaulted): void |
| `defaultDate` | `?DateTime` | Optional | Default Date | getDefaultDate(): ?\DateTime | setDefaultDate(?\DateTime defaultDate): void |
| `isCovenantLite` | `?bool` | Optional | Is Covenant Lite | getIsCovenantLite(): ?bool | setIsCovenantLite(?bool isCovenantLite): void |
| `is144A` | `?bool` | Optional | Is 144A | getIs144A(): ?bool | setIs144A(?bool is144A): void |
| `isEomPaying` | `?bool` | Optional | Is End Of Month Paying | getIsEomPaying(): ?bool | setIsEomPaying(?bool isEomPaying): void |

## Example (as JSON)

```json
{
  "assetId": 12345,
  "issuerBorrowerId": 12345,
  "issuerBorrowerName": "Dynegy Holdings Inc",
  "issuerCusip": "12345ABC",
  "issuerBloombergTicker": "AAABBB",
  "assetType": "Facility",
  "subAssetType": "Term Loan",
  "assetName": "Term Loan",
  "isin": "ABC1234EFG^",
  "lin": "ABC1234EFG^",
  "bloombergId": "ABC1234EFG^",
  "sedolId": "ABC1234EFG^",
  "securityLevel": "ABCD",
  "securityLevelDescription": "ABC1234EFG^",
  "lienTypeDescription": "First Lien",
  "couponType": "F",
  "couponTypeDescription": "Fixed",
  "interestRateType": "V",
  "interestRateTypeDescription": "Floating",
  "couponIndex": "PR",
  "couponIndexDescription": "Prime^",
  "effectiveDate": "2025-05-22",
  "issueDate": "2025-05-22",
  "liborSpread": 0.14,
  "primeSpread": 0.14,
  "eurIBORSpread": 0.14,
  "stiborSpread": 0.14,
  "fedFundsSpread": 0.14,
  "sofrSpread": 0.14,
  "sonaSpread": 0.14,
  "estrSpread": 0.14,
  "tonaSpread": 0.14,
  "sarnSpread": 0.14,
  "bsbySpread": 0.14,
  "liborFloor": 0.14,
  "primeFloor": 0.14,
  "eurIborFloor": 0.14,
  "stiborFloor": 0.14,
  "fedFundsFloor": 0.14,
  "sofrFloor": 0.14,
  "sonaFloor": 0.14,
  "estrFloor": 0.14,
  "tonaFloor": 0.14,
  "sarnFloor": 0.14,
  "bsbyFloor": 0.14,
  "sofrCurrentSpreadAdjustment": 0.14,
  "sonaCurrentSpreadAdjustment": 0.14,
  "estrCurrentSpreadAdjustment": 0.14,
  "tonaCurrentSpreadAdjustment": 0.14,
  "sarnCurrentSpreadAdjustment": 0.14,
  "bsbyCurrentSpreadAdjustment": 0.14,
  "currentCoupon": 0.14,
  "originalCommitmentAmount": 0.14,
  "globalCommitmentAmount": 0.14,
  "globalFundedAmount": 0.14,
  "issuePrice": 0.14,
  "currency": "USD",
  "maturityDate": "2025-05-22",
  "assetStatus": "Actively Maintained",
  "assetStatusCode": "A",
  "countryCode": "USA",
  "countryName": "United States of America",
  "firstPaymentDate": "2025-05-22",
  "interestAccrualBeginDate": "2025-05-22",
  "interestAccrualMethod": "A0",
  "interestAccrualMethodDescription": "Actual/360",
  "interestPaymentPeriod": "M001",
  "interestPaymentPeriodDescription": "1 Month",
  "pikAccrualRate": 0.14,
  "businessDayRule": "NBD",
  "businessDayRuleDescription": "Next Business Day",
  "isDefaulted": false,
  "defaultDate": "2025-05-22",
  "isCovenantLite": false,
  "is144A": false,
  "isEOMPaying": false
}
```

