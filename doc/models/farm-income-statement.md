
# Farm Income Statement

Farm Income Statement for IRS Form 1040 Schedule F

*This model accepts additional fields of type object.*

## Structure

`FarmIncomeStatement`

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
| `CropOrActivity` | `string` | Optional | Box A, Principal crop or activity |
| `Sales` | `double?` | Optional | Box 1a, Sales of livestock and other resale items |
| `CostOfItemsSold` | `double?` | Optional | Box 1b, Cost or other basis of livestock or other items |
| `SalesOfRaised` | `double?` | Optional | Box 2, Sales of livestock, produce, grains, and other products you raised |
| `CoopDistributions` | `double?` | Optional | Box 3a, Cooperative distributions |
| `AgProgramPayments` | `double?` | Optional | Box 4a, Agricultural program payments |
| `CccLoans` | `double?` | Optional | Box 5a, Commodity Credit Corporation (CCC) loans reported under election |
| `CropInsuranceProceeds` | `double?` | Optional | Box 6a, Crop insurance proceeds and federal crop disaster payments |
| `CustomHireIncome` | `double?` | Optional | Box 7, Custom hire (machine work) income |
| `OtherIncome` | [`List<DescriptionAndAmount>`](../../doc/models/description-and-amount.md) | Optional | Box 8, Other income |
| `CarAndTruck` | `double?` | Optional | Box 10, Car and truck expenses |
| `Chemicals` | `double?` | Optional | Box 11, Chemicals |
| `Conservation` | `double?` | Optional | Box 12, Conservation expenses |
| `CustomHireExpenses` | `double?` | Optional | Box 13, Custom hire (machine work) |
| `Depreciation` | `double?` | Optional | Box 14, Depreciation |
| `EmployeeBenefitPrograms` | `double?` | Optional | Box 15, Employee benefit programs |
| `Feed` | `double?` | Optional | Box 16, Feed |
| `Fertilizers` | `double?` | Optional | Box 17, Fertilizers and lime |
| `Freight` | `double?` | Optional | Box 18, Freight and trucking |
| `Fuel` | `double?` | Optional | Box 19, Gasoline, fuel, and oil |
| `Insurance` | `double?` | Optional | Box 20, Insurance (other than health) |
| `MortgageInterest` | `double?` | Optional | Box 21a, Mortgage Interest |
| `OtherInterest` | `double?` | Optional | Box 21b, Other interest |
| `LaborHired` | `double?` | Optional | Box 22, Labor hired |
| `Pension` | `double?` | Optional | Box 23, Pension and profit-sharing plans |
| `EquipmentRent` | `double?` | Optional | Box 24a, Rent or lease: Vehicles, machinery, equipment |
| `OtherRent` | `double?` | Optional | Box 24b, Rent or lease: Other |
| `Repairs` | `double?` | Optional | Box 25, Repairs and maintenance |
| `Seeds` | `double?` | Optional | Box 26, Seeds and plants |
| `Storage` | `double?` | Optional | Box 27, Storage and warehousing |
| `Supplies` | `double?` | Optional | Box 28, Supplies |
| `Taxes` | `double?` | Optional | Box 29, Taxes |
| `Utilities` | `double?` | Optional | Box 30, Utilities |
| `Veterinary` | `double?` | Optional | Box 31, Veterinary, breeding, and medicine |
| `OtherExpenses` | [`List<DescriptionAndAmount>`](../../doc/models/description-and-amount.md) | Optional | Box 32, Other expenses |
| `CapitalExpenditures` | [`List<DateAndAmount>`](../../doc/models/date-and-amount.md) | Optional | Capital expenditures, for use in calculating Depreciation |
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
  "taxFormId": "taxFormId8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

