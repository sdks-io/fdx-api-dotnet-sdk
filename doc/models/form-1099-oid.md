
# Form 1099 Oid

Original Issue Discount, from PAYER (1st-2nd boxes as issuer) to RECIPIENT (3rd-4th boxes)

*This model accepts additional fields of type object.*

## Structure

`Form1099Oid`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TaxYear` | `int?` | Optional | Year for which taxes are being paid<br><br>**Constraints**: `>= 2018`, `<= 2050` |
| `Corrected` | `bool?` | Optional | True to indicate this is a corrected tax form |
| `AccountId` | `string` | Optional | Long-term persistent identity of the source account. Not the account number<br><br>**Constraints**: *Maximum Length*: `256` |
| `TaxFormId` | `string` | Optional | Long-term persistent id for this tax form. Depending upon the data provider, this may be the same id as the enclosing tax statement id, or this may be a different id, or this id may be omitted.<br><br>**Constraints**: *Maximum Length*: `256` |
| `TaxFormDate` | `DateTime?` | Optional | Date of production or delivery of the tax form |
| `AdditionalInformation` | `string` | Optional | Additional explanation text or content about this tax form |
| `TaxFormType` | [`TypeFormType1?`](../../doc/models/type-form-type-1.md) | Optional | Enumerated name of the tax form entity e.g. "TaxW2" |
| `Issuer` | [`TaxParty8`](../../doc/models/tax-party-8.md) | Optional | Issuer's name, address, phone, and TIN. Issuer data need only be transmitted on enclosing TaxStatement, if it is the same on all its included tax forms. |
| `Recipient` | [`TaxParty1`](../../doc/models/tax-party-1.md) | Optional | Recipient's name, address, phone, and TIN. Recipient data need only be transmitted on enclosing TaxStatement, if it is the same on all its included tax forms. |
| `Attributes` | [`List<TaxFormAttribute>`](../../doc/models/tax-form-attribute.md) | Optional | Additional attributes for this tax form when defined fields are not available. Some specific additional attributes already defined by providers: Fields required by [IRS FIRE](https://www.irs.gov/e-file-providers/filing-information-returns-electronically-fire): Name Control, Type of Identification Number (EIN, SSN, ITIN, ATIN). (ATIN is tax ID number for pending adoptions.) Tax form provider field for taxpayer notification: Recipient Email Address. |
| `Error` | [`Error1`](../../doc/models/error-1.md) | Optional | Present if an error was encountered while retrieving this form |
| `Links` | [`List<HateoasLink>`](../../doc/models/hateoas-link.md) | Optional | Links to retrieve this form as data or image, or to invoke other APIs |
| `ForeignAccountTaxCompliance` | `bool?` | Optional | FATCA filing requirement |
| `AccountNumber` | `string` | Optional | Account number |
| `OriginalIssueDiscount` | `double?` | Optional | Box 1, Original issue discount |
| `OtherPeriodicInterest` | `double?` | Optional | Box 2, Other periodic interest |
| `EarlyWithdrawalPenalty` | `double?` | Optional | Box 3, Early withdrawal penalty |
| `FederalTaxWithheld` | `double?` | Optional | Box 4, Federal income tax withheld |
| `MarketDiscount` | `double?` | Optional | Box 5, Market discount |
| `AcquisitionPremium` | `double?` | Optional | Box 6, Acquisition premium |
| `OidDescription` | `string` | Optional | Box 7, Description |
| `DiscountOnTreasuryObligations` | `double?` | Optional | Box 8, Original issue discount on U.S. Treasury obligations |
| `InvestmentExpenses` | `double?` | Optional | Box 9, Investment expenses |
| `BondPremium` | `double?` | Optional | Box 10, Bond premium |
| `TaxExemptOid` | `double?` | Optional | Box 11, Tax-exempt OID |
| `StateAndLocal` | [`List<StateAndLocalTaxWithholding>`](../../doc/models/state-and-local-tax-withholding.md) | Optional | Boxes 12-14, State and Local tax withheld |
| `StateExemptOid` | [`List<DescriptionAndAmount>`](../../doc/models/description-and-amount.md) | Optional | Supplemental: State name and tax-exempt OID by state |
| `SecondTinNotice` | `bool?` | Optional | Second TIN Notice |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "taxYear": 2023,
  "taxFormDate": "2021-07-15",
  "attributes": [
    {
      "name": "nameControl",
      "value": "WILC"
    },
    {
      "name": "recipientIdType",
      "value": "EIN",
      "code": "1"
    },
    {
      "name": "recipientIdType",
      "value": "SSN",
      "code": "2"
    },
    {
      "name": "recipientIdType",
      "value": "ITIN",
      "code": "2"
    },
    {
      "name": "recipientIdType",
      "value": "ATIN",
      "code": "2"
    }
  ],
  "corrected": false,
  "accountId": "accountId8",
  "taxFormId": "taxFormId6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

