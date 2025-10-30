
# Form W2

Wage and Tax Statement, from Employer (boxes b-c as issuer) to Employee (boxes a, e-f as recipient)

*This model accepts additional fields of type object.*

## Structure

`FormW2`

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
| `ControlNumber` | `string` | Optional | Control number |
| `Wages` | `double?` | Optional | Box 1, Wages, tips, other compensation |
| `FederalTaxWithheld` | `double?` | Optional | Box 2, Federal income tax withheld |
| `SocialSecurityWages` | `double?` | Optional | Box 3, Social security wages |
| `SocialSecurityTaxWithheld` | `double?` | Optional | Box 4, Social security tax withheld |
| `MedicareWages` | `double?` | Optional | Box 5, Medicare wages and tips |
| `MedicareTaxWithheld` | `double?` | Optional | Box 6, Medicare tax withheld |
| `SocialSecurityTips` | `double?` | Optional | Box 7, Social security tips |
| `AllocatedTips` | `double?` | Optional | Box 8, Allocated tips |
| `DependentCareBenefit` | `double?` | Optional | Box 10, Dependent care benefits |
| `NonQualifiedPlan` | `double?` | Optional | Box 11, Nonqualified plans |
| `Codes` | [`List<CodeAndAmount>`](../../doc/models/code-and-amount.md) | Optional | Box 12, Codes and amounts |
| `Statutory` | `bool?` | Optional | Box 13, Statutory employee |
| `RetirementPlan` | `bool?` | Optional | Box 13, Retirement plan |
| `ThirdPartySickPay` | `bool?` | Optional | Box 13, Third-party sick pay |
| `EsppQualified` | `double?` | Optional | Employee Stock Purchase Plan Qualified Disposition amount |
| `EsppNonQualified` | `double?` | Optional | Employee Stock Purchase Plan Nonqualified Disposition amount |
| `Other` | [`List<DescriptionAndAmount>`](../../doc/models/description-and-amount.md) | Optional | Box 14, Other descriptions and amounts |
| `StateAndLocal` | [`List<StateAndLocalTaxWithholding>`](../../doc/models/state-and-local-tax-withholding.md) | Optional | Boxes 15-20, State and Local tax withholding |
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
  "accountId": "accountId4",
  "taxFormId": "taxFormId2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

