
# Form 1099 Div

Dividends and Distributions, from PAYER (1st-2nd boxes as issuer) to RECIPIENT (3rd-6th boxes)

*This model accepts additional fields of type object.*

## Structure

`Form1099Div`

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
| `AccountNumber` | `string` | Optional | Account number |
| `OrdinaryDividends` | `double?` | Optional | Box 1a, Total ordinary dividends |
| `QualifiedDividends` | `double?` | Optional | Box 1b, Qualified dividends |
| `TotalCapitalGain` | `double?` | Optional | Box 2a, Total capital gain distributions |
| `Unrecaptured1250Gain` | `double?` | Optional | Box 2b, Unrecaptured Section 1250 gain |
| `Section1202Gain` | `double?` | Optional | Box 2c, Section 1202 gain |
| `CollectiblesGain` | `double?` | Optional | Box 2d, Collectibles (28%) gain |
| `Section897Dividends` | `double?` | Optional | Box 2e, Section 897 ordinary dividends |
| `Section897CapitalGain` | `double?` | Optional | Box 2f, Section 897 capital gain |
| `NonTaxableDistribution` | `double?` | Optional | Box 3, Nondividend distributions |
| `FederalTaxWithheld` | `double?` | Optional | Box 4, Federal income tax withheld |
| `Section199ADividends` | `double?` | Optional | Box 5, Section 199A dividends |
| `InvestmentExpenses` | `double?` | Optional | Box 6, Investment expenses |
| `ForeignTaxPaid` | `double?` | Optional | Box 7, Foreign tax paid |
| `ForeignCountry` | `string` | Optional | Box 8, Foreign country or U.S. possession |
| `CashLiquidation` | `double?` | Optional | Box 9, Cash liquidation distributions |
| `NonCashLiquidation` | `double?` | Optional | Box 10, Noncash liquidation distributions |
| `ForeignAccountTaxCompliance` | `bool?` | Optional | Box 11, FATCA filing requirement |
| `TaxExemptInterestDividend` | `double?` | Optional | Box 12, Exempt-interest dividends |
| `SpecifiedPabInterestDividend` | `double?` | Optional | Box 13, Specified private activity bond interest dividends |
| `StateAndLocal` | [`List<StateAndLocalTaxWithholding>`](../../doc/models/state-and-local-tax-withholding.md) | Optional | Boxes 14-16, State and Local tax withholding |
| `ForeignIncomes` | [`List<DescriptionAndAmount>`](../../doc/models/description-and-amount.md) | Optional | Foreign income information |
| `StateTaxExemptIncomes` | [`List<DescriptionAndAmount>`](../../doc/models/description-and-amount.md) | Optional | Tax exempt income state information |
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
  "accountId": "accountId2",
  "taxFormId": "taxFormId0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

