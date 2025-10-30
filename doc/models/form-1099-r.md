
# Form 1099 R

Distributions from Pensions, Annuities, Retirement or Profit-Sharing Plans, IRAs, Insurance Contracts, etc., from PAYER (1st-2nd boxes as issuer) to RECIPIENT (3rd-4th boxes)

*This model accepts additional fields of type object.*

## Structure

`Form1099R`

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
| `AllocableToIrr` | `double?` | Optional | Box 10, Amount allocable to IRR within 5 years |
| `FirstYearOfRoth` | `int?` | Optional | Box 11, First year of designated Roth contributions. A four-digit year. (Like `TaxYear` definition, but lower minimum since first year of Roth IRAs was 1997)<br><br>**Constraints**: `>= 1997`, `<= 2050` |
| `RecipientAccountNumber` | `string` | Optional | Account number |
| `GrossDistribution` | `double?` | Optional | Box 1, Gross distribution |
| `TaxableAmount` | `double?` | Optional | Box 2a, Taxable amount |
| `TaxableAmountNotDetermined` | `bool?` | Optional | Box 2b, Taxable amount not determined |
| `TotalDistribution` | `bool?` | Optional | Box 2c, Total distribution |
| `CapitalGain` | `double?` | Optional | Box 3, Capital gain |
| `FederalTaxWithheld` | `double?` | Optional | Box 4, Federal income tax withheld |
| `EmployeeContributions` | `double?` | Optional | Box 5, Employee contributions |
| `NetUnrealizedAppreciation` | `double?` | Optional | Box 6, Net unrealized appreciation |
| `DistributionCodes` | `List<string>` | Optional | Box 7, Distribution codes |
| `IraSepSimple` | `bool?` | Optional | Box 7b, IRA/SEP/SIMPLE |
| `OtherAmount` | `double?` | Optional | Box 8, Other |
| `OtherPercent` | `double?` | Optional | Box 8, Other percent |
| `YourPercentOfTotal` | `double?` | Optional | Box 9a, Your percent of total distribution |
| `TotalEmployeeContributions` | `double?` | Optional | Box 9b, Total employee contributions |
| `ForeignAccountTaxCompliance` | `bool?` | Optional | Box 12, FATCA filing requirement |
| `DateOfPayment` | `DateTime?` | Optional | Box 13, Date of payment |
| `StateAndLocal` | [`List<StateAndLocalTaxWithholding>`](../../doc/models/state-and-local-tax-withholding.md) | Optional | Boxes 14-19, State and Local tax withholding |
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
  "firstYearOfRoth": 2020,
  "dateOfPayment": "2021-07-15",
  "corrected": false,
  "accountId": "accountId8",
  "taxFormId": "taxFormId6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

