
# Form 1042 S

Foreign Person's U.S. Source Income Subject to Withholding, from WithholdingAgent (boxes 12a-i) to Recipient (boxes 13a-j, 13l as form1042Recipient)

*This model accepts additional fields of type object.*

## Structure

`Form1042S`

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
| `FormId` | `string` | Optional | Unique form identifier |
| `Amended` | `bool?` | Optional | Amended |
| `AmendmentNumber` | `int?` | Optional | Amendment number |
| `IncomeTypeCode` | `string` | Optional | Box 1, Income code |
| `GrossIncome` | `double?` | Optional | Box 2, Gross income |
| `ChapterIndicator` | `string` | Optional | Box 3, Chapter indicator |
| `Ch3ExemptionCode` | `string` | Optional | Box 3a, Exemption code |
| `Ch3TaxRate` | `double?` | Optional | Box 3b, Tax rate |
| `Ch4ExemptionCode` | `string` | Optional | Box 4a, Exemption code |
| `Ch4TaxRate` | `double?` | Optional | Box 4b, Tax rate |
| `WithholdingAllowance` | `double?` | Optional | Box 5, Withholding allowance |
| `NetIncome` | `double?` | Optional | Box 6, Net income |
| `FederalTaxWithheld` | `double?` | Optional | Box 7a, Federal tax withheld |
| `EscrowProceduresApplied` | `bool?` | Optional | Box 7b, Check if federal tax withheld was not deposited with the IRS because escrow procedures were applied |
| `SubsequentYear` | `bool?` | Optional | Box 7c, Check if withholding occurred in subsequent year with respect to a partnership interest |
| `OtherAgentsTaxWithheld` | `double?` | Optional | Box 8, Tax withheld by other agents |
| `RecipientRepaidAmount` | `double?` | Optional | Box 9, Overwithheld tax repaid to recipient pursuant to adjustment procedures |
| `TotalTaxWithholdingCredit` | `double?` | Optional | Box 10, Total withholding credit |
| `WithholdingAgentTaxPaid` | `double?` | Optional | Box 11, Tax paid by withholding agent (amounts not withheld) |
| `WithholdingAgent` | [`Form1042SAgent1`](../../doc/models/form-1042-s-agent-1.md) | Optional | Boxes 12a-i, Withholding agent |
| `Form1042Recipient` | [`Form1042SRecipient1`](../../doc/models/form-1042-s-recipient-1.md) | Optional | Boxes 13a-j, 13l, Recipient for Form 1042-S |
| `AccountNumber` | `string` | Optional | Box 13k, Recipient account number |
| `Primary` | [`Form1042SAgent2`](../../doc/models/form-1042-s-agent-2.md) | Optional | Boxes 14a-b, Primary Withholding Agent |
| `ProrataBasisReporting` | `bool?` | Optional | Box 15, Check if pro-rata basis reporting |
| `Intermediary` | [`Form1042SAgent3`](../../doc/models/form-1042-s-agent-3.md) | Optional | Boxes 15a-i, Intermediary or flow thru entity |
| `Payer` | [`Form1042SAgent4`](../../doc/models/form-1042-s-agent-4.md) | Optional | Boxes 16a-e, Payer |
| `StateAndLocal` | [`StateAndLocalTaxWithholding1`](../../doc/models/state-and-local-tax-withholding-1.md) | Optional | Box 17, State and Local tax withholding |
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
  "accountId": "accountId6",
  "taxFormId": "taxFormId6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

