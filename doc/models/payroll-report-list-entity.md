
# Payroll Report List Entity

Response object for /payroll/report API with list of reports available

*This model accepts additional fields of type object.*

## Structure

`PayrollReportListEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Summaries` | [`List<PayrollReportSummaryEntity>`](../../doc/models/payroll-report-summary-entity.md) | Optional | Zero or more PayrollReportSummaries for lightweight response |
| `Reports` | [`List<PayrollReportEntity>`](../../doc/models/payroll-report-entity.md) | Optional | Zero or more PayrollReports, for details response |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "summaries": [
    {
      "reportId": "reportId0",
      "reportType": "VOE",
      "generationDate": "2016-03-13",
      "dataAsOf": "2016-03-13",
      "employeeId": "employeeId6",
      "employeeName": {
        "first": "first4",
        "middle": "middle4",
        "last": "last2",
        "suffix": "suffix2",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "employerId": "employerId4",
      "employerName": {
        "name1": "name14",
        "name2": "name28",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "links": [
        {
          "href": "href6",
          "action": "PATCH",
          "rel": "rel0",
          "types": [
            "application/json",
            "application/pdf"
          ],
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "href": "href6",
          "action": "PATCH",
          "rel": "rel0",
          "types": [
            "application/json",
            "application/pdf"
          ],
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "reportId": "reportId0",
      "reportType": "VOE",
      "generationDate": "2016-03-13",
      "dataAsOf": "2016-03-13",
      "employeeId": "employeeId6",
      "employeeName": {
        "first": "first4",
        "middle": "middle4",
        "last": "last2",
        "suffix": "suffix2",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "employerId": "employerId4",
      "employerName": {
        "name1": "name14",
        "name2": "name28",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "links": [
        {
          "href": "href6",
          "action": "PATCH",
          "rel": "rel0",
          "types": [
            "application/json",
            "application/pdf"
          ],
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "href": "href6",
          "action": "PATCH",
          "rel": "rel0",
          "types": [
            "application/json",
            "application/pdf"
          ],
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "reports": [
    {
      "reportId": "reportId8",
      "reportType": "VOE",
      "generationDate": "2016-03-13",
      "dataAsOf": "2016-03-13",
      "employee": {
        "emails": [
          "emails7"
        ],
        "addresses": [
          {
            "line1": "line16",
            "line2": "line28",
            "line3": "line36",
            "city": "city4",
            "region": "region0",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          }
        ],
        "telephones": [
          {
            "type": "FAX",
            "country": "country0",
            "number": "number4",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          {
            "type": "FAX",
            "country": "country0",
            "number": "number4",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          {
            "type": "FAX",
            "country": "country0",
            "number": "number4",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          }
        ],
        "dateOfBirth": "2016-03-13",
        "taxId": "taxId4",
        "name": {
          "first": "first6",
          "middle": "middle6",
          "last": "last0",
          "suffix": "suffix0",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "employment": {
        "employer": {
          "employerId": "employerId2",
          "name": {
            "name1": "name10",
            "name2": "name24",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "dbas": [
            "dbas1"
          ],
          "taxId": "taxId8",
          "taxIdCountry": "SK",
          "contacts": {
            "emails": [
              "emails7",
              "emails8",
              "emails9"
            ],
            "addresses": [
              {
                "line1": "line16",
                "line2": "line28",
                "line3": "line36",
                "city": "city4",
                "region": "region0",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "line1": "line16",
                "line2": "line28",
                "line3": "line36",
                "city": "city4",
                "region": "region0",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "line1": "line16",
                "line2": "line28",
                "line3": "line36",
                "city": "city4",
                "region": "region0",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              }
            ],
            "telephones": [
              {
                "type": "FAX",
                "country": "country0",
                "number": "number4",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "type": "FAX",
                "country": "country0",
                "number": "number4",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              }
            ],
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "jobTitle": "jobTitle6",
        "originalHireDate": "2016-03-13",
        "mostRecentHireDate": "2016-03-13",
        "endDate": "2016-03-13",
        "status": "ACTIVE",
        "supplementalStatus": "VACATION",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "incomes": [
        {
          "baseRate": {
            "rate": {
              "amount": 238.12,
              "currency": "JPY",
              "exampleAdditionalProperty": {
                "key1": "val1",
                "key2": "val2"
              }
            },
            "rateType": "HOURLY",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "payrollFrequency": "SEMI_MONTHLY",
          "latestPayDate": "2016-03-13",
          "latestPayPeriodEndDate": "2016-03-13",
          "annualPay": {
            "year": 218,
            "grossPay": {
              "total": {
                "amount": 71.32,
                "currency": "DOP",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "base": {
                "amount": 221.48,
                "currency": "TJS",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "bonus": {
                "amount": 28.78,
                "currency": "MMK",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "commission": {
                "amount": 19.08,
                "currency": "ISK",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "overtime": {
                "amount": 44.08,
                "currency": "XTS",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "otherEarnings": [
                {
                  "amount": 117.02,
                  "currency": "MDL",
                  "name": "name0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                {
                  "amount": 117.02,
                  "currency": "MDL",
                  "name": "name0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                }
              ],
              "exampleAdditionalProperty": {
                "key1": "val1",
                "key2": "val2"
              }
            },
            "netPay": {
              "amount": 9.88,
              "currency": "BBD",
              "exampleAdditionalProperty": {
                "key1": "val1",
                "key2": "val2"
              }
            },
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "baseRate": {
            "rate": {
              "amount": 238.12,
              "currency": "JPY",
              "exampleAdditionalProperty": {
                "key1": "val1",
                "key2": "val2"
              }
            },
            "rateType": "HOURLY",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "payrollFrequency": "SEMI_MONTHLY",
          "latestPayDate": "2016-03-13",
          "latestPayPeriodEndDate": "2016-03-13",
          "annualPay": {
            "year": 218,
            "grossPay": {
              "total": {
                "amount": 71.32,
                "currency": "DOP",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "base": {
                "amount": 221.48,
                "currency": "TJS",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "bonus": {
                "amount": 28.78,
                "currency": "MMK",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "commission": {
                "amount": 19.08,
                "currency": "ISK",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "overtime": {
                "amount": 44.08,
                "currency": "XTS",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "otherEarnings": [
                {
                  "amount": 117.02,
                  "currency": "MDL",
                  "name": "name0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                {
                  "amount": 117.02,
                  "currency": "MDL",
                  "name": "name0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                }
              ],
              "exampleAdditionalProperty": {
                "key1": "val1",
                "key2": "val2"
              }
            },
            "netPay": {
              "amount": 9.88,
              "currency": "BBD",
              "exampleAdditionalProperty": {
                "key1": "val1",
                "key2": "val2"
              }
            },
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "links": [
        {
          "href": "href6",
          "action": "PATCH",
          "rel": "rel0",
          "types": [
            "application/json",
            "application/pdf"
          ],
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "reportId": "reportId8",
      "reportType": "VOE",
      "generationDate": "2016-03-13",
      "dataAsOf": "2016-03-13",
      "employee": {
        "emails": [
          "emails7"
        ],
        "addresses": [
          {
            "line1": "line16",
            "line2": "line28",
            "line3": "line36",
            "city": "city4",
            "region": "region0",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          }
        ],
        "telephones": [
          {
            "type": "FAX",
            "country": "country0",
            "number": "number4",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          {
            "type": "FAX",
            "country": "country0",
            "number": "number4",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          {
            "type": "FAX",
            "country": "country0",
            "number": "number4",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          }
        ],
        "dateOfBirth": "2016-03-13",
        "taxId": "taxId4",
        "name": {
          "first": "first6",
          "middle": "middle6",
          "last": "last0",
          "suffix": "suffix0",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "employment": {
        "employer": {
          "employerId": "employerId2",
          "name": {
            "name1": "name10",
            "name2": "name24",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "dbas": [
            "dbas1"
          ],
          "taxId": "taxId8",
          "taxIdCountry": "SK",
          "contacts": {
            "emails": [
              "emails7",
              "emails8",
              "emails9"
            ],
            "addresses": [
              {
                "line1": "line16",
                "line2": "line28",
                "line3": "line36",
                "city": "city4",
                "region": "region0",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "line1": "line16",
                "line2": "line28",
                "line3": "line36",
                "city": "city4",
                "region": "region0",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "line1": "line16",
                "line2": "line28",
                "line3": "line36",
                "city": "city4",
                "region": "region0",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              }
            ],
            "telephones": [
              {
                "type": "FAX",
                "country": "country0",
                "number": "number4",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "type": "FAX",
                "country": "country0",
                "number": "number4",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              }
            ],
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "jobTitle": "jobTitle6",
        "originalHireDate": "2016-03-13",
        "mostRecentHireDate": "2016-03-13",
        "endDate": "2016-03-13",
        "status": "ACTIVE",
        "supplementalStatus": "VACATION",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "incomes": [
        {
          "baseRate": {
            "rate": {
              "amount": 238.12,
              "currency": "JPY",
              "exampleAdditionalProperty": {
                "key1": "val1",
                "key2": "val2"
              }
            },
            "rateType": "HOURLY",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "payrollFrequency": "SEMI_MONTHLY",
          "latestPayDate": "2016-03-13",
          "latestPayPeriodEndDate": "2016-03-13",
          "annualPay": {
            "year": 218,
            "grossPay": {
              "total": {
                "amount": 71.32,
                "currency": "DOP",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "base": {
                "amount": 221.48,
                "currency": "TJS",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "bonus": {
                "amount": 28.78,
                "currency": "MMK",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "commission": {
                "amount": 19.08,
                "currency": "ISK",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "overtime": {
                "amount": 44.08,
                "currency": "XTS",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "otherEarnings": [
                {
                  "amount": 117.02,
                  "currency": "MDL",
                  "name": "name0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                {
                  "amount": 117.02,
                  "currency": "MDL",
                  "name": "name0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                }
              ],
              "exampleAdditionalProperty": {
                "key1": "val1",
                "key2": "val2"
              }
            },
            "netPay": {
              "amount": 9.88,
              "currency": "BBD",
              "exampleAdditionalProperty": {
                "key1": "val1",
                "key2": "val2"
              }
            },
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "baseRate": {
            "rate": {
              "amount": 238.12,
              "currency": "JPY",
              "exampleAdditionalProperty": {
                "key1": "val1",
                "key2": "val2"
              }
            },
            "rateType": "HOURLY",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "payrollFrequency": "SEMI_MONTHLY",
          "latestPayDate": "2016-03-13",
          "latestPayPeriodEndDate": "2016-03-13",
          "annualPay": {
            "year": 218,
            "grossPay": {
              "total": {
                "amount": 71.32,
                "currency": "DOP",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "base": {
                "amount": 221.48,
                "currency": "TJS",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "bonus": {
                "amount": 28.78,
                "currency": "MMK",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "commission": {
                "amount": 19.08,
                "currency": "ISK",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "overtime": {
                "amount": 44.08,
                "currency": "XTS",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "otherEarnings": [
                {
                  "amount": 117.02,
                  "currency": "MDL",
                  "name": "name0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                {
                  "amount": 117.02,
                  "currency": "MDL",
                  "name": "name0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                }
              ],
              "exampleAdditionalProperty": {
                "key1": "val1",
                "key2": "val2"
              }
            },
            "netPay": {
              "amount": 9.88,
              "currency": "BBD",
              "exampleAdditionalProperty": {
                "key1": "val1",
                "key2": "val2"
              }
            },
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "links": [
        {
          "href": "href6",
          "action": "PATCH",
          "rel": "rel0",
          "types": [
            "application/json",
            "application/pdf"
          ],
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "reportId": "reportId8",
      "reportType": "VOE",
      "generationDate": "2016-03-13",
      "dataAsOf": "2016-03-13",
      "employee": {
        "emails": [
          "emails7"
        ],
        "addresses": [
          {
            "line1": "line16",
            "line2": "line28",
            "line3": "line36",
            "city": "city4",
            "region": "region0",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          }
        ],
        "telephones": [
          {
            "type": "FAX",
            "country": "country0",
            "number": "number4",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          {
            "type": "FAX",
            "country": "country0",
            "number": "number4",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          {
            "type": "FAX",
            "country": "country0",
            "number": "number4",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          }
        ],
        "dateOfBirth": "2016-03-13",
        "taxId": "taxId4",
        "name": {
          "first": "first6",
          "middle": "middle6",
          "last": "last0",
          "suffix": "suffix0",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "employment": {
        "employer": {
          "employerId": "employerId2",
          "name": {
            "name1": "name10",
            "name2": "name24",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "dbas": [
            "dbas1"
          ],
          "taxId": "taxId8",
          "taxIdCountry": "SK",
          "contacts": {
            "emails": [
              "emails7",
              "emails8",
              "emails9"
            ],
            "addresses": [
              {
                "line1": "line16",
                "line2": "line28",
                "line3": "line36",
                "city": "city4",
                "region": "region0",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "line1": "line16",
                "line2": "line28",
                "line3": "line36",
                "city": "city4",
                "region": "region0",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "line1": "line16",
                "line2": "line28",
                "line3": "line36",
                "city": "city4",
                "region": "region0",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              }
            ],
            "telephones": [
              {
                "type": "FAX",
                "country": "country0",
                "number": "number4",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "type": "FAX",
                "country": "country0",
                "number": "number4",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              }
            ],
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "jobTitle": "jobTitle6",
        "originalHireDate": "2016-03-13",
        "mostRecentHireDate": "2016-03-13",
        "endDate": "2016-03-13",
        "status": "ACTIVE",
        "supplementalStatus": "VACATION",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "incomes": [
        {
          "baseRate": {
            "rate": {
              "amount": 238.12,
              "currency": "JPY",
              "exampleAdditionalProperty": {
                "key1": "val1",
                "key2": "val2"
              }
            },
            "rateType": "HOURLY",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "payrollFrequency": "SEMI_MONTHLY",
          "latestPayDate": "2016-03-13",
          "latestPayPeriodEndDate": "2016-03-13",
          "annualPay": {
            "year": 218,
            "grossPay": {
              "total": {
                "amount": 71.32,
                "currency": "DOP",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "base": {
                "amount": 221.48,
                "currency": "TJS",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "bonus": {
                "amount": 28.78,
                "currency": "MMK",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "commission": {
                "amount": 19.08,
                "currency": "ISK",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "overtime": {
                "amount": 44.08,
                "currency": "XTS",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "otherEarnings": [
                {
                  "amount": 117.02,
                  "currency": "MDL",
                  "name": "name0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                {
                  "amount": 117.02,
                  "currency": "MDL",
                  "name": "name0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                }
              ],
              "exampleAdditionalProperty": {
                "key1": "val1",
                "key2": "val2"
              }
            },
            "netPay": {
              "amount": 9.88,
              "currency": "BBD",
              "exampleAdditionalProperty": {
                "key1": "val1",
                "key2": "val2"
              }
            },
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "baseRate": {
            "rate": {
              "amount": 238.12,
              "currency": "JPY",
              "exampleAdditionalProperty": {
                "key1": "val1",
                "key2": "val2"
              }
            },
            "rateType": "HOURLY",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "payrollFrequency": "SEMI_MONTHLY",
          "latestPayDate": "2016-03-13",
          "latestPayPeriodEndDate": "2016-03-13",
          "annualPay": {
            "year": 218,
            "grossPay": {
              "total": {
                "amount": 71.32,
                "currency": "DOP",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "base": {
                "amount": 221.48,
                "currency": "TJS",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "bonus": {
                "amount": 28.78,
                "currency": "MMK",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "commission": {
                "amount": 19.08,
                "currency": "ISK",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "overtime": {
                "amount": 44.08,
                "currency": "XTS",
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "otherEarnings": [
                {
                  "amount": 117.02,
                  "currency": "MDL",
                  "name": "name0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                {
                  "amount": 117.02,
                  "currency": "MDL",
                  "name": "name0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                }
              ],
              "exampleAdditionalProperty": {
                "key1": "val1",
                "key2": "val2"
              }
            },
            "netPay": {
              "amount": 9.88,
              "currency": "BBD",
              "exampleAdditionalProperty": {
                "key1": "val1",
                "key2": "val2"
              }
            },
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "links": [
        {
          "href": "href6",
          "action": "PATCH",
          "rel": "rel0",
          "types": [
            "application/json",
            "application/pdf"
          ],
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

