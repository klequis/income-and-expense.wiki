# Database Collections

## accounts

The accounts collection contains information about each bank account. 

```
{
  "_id": ObjectId("5e46eef3626be23800bbb040"),
  "acctId": "[name].[institutionName].[accountType].[accountNumLast4]",
  "dataFileName": "[name].[institutionName].[accountType].[accountNumLast4].csv",
  "hasHeaders: boolean,
  "hasCreditDebFields": boolean,
  "colMap": {
    date: number,
    description: number,
    debit: number,
    credit: number,
    type: number,
    checkNumber: number
  }

}
```


### `fieldToCol`

`fieldToCol` is an `Object` in the accounts collection. A property for each possible field in data collection. Each field property has a `col` property and optionally a `parse` property.

- `col` is the column in the data file in which the data for this field can be found. For example, if populating `fieldToCol.date.col` and the data (csv) file has the date in its second col, this field would contain `2`.
- `parse` is specific to data files that have a single Amount field instead of separate Credit & Debit fields. When a file has a single Amount column it could contain 
  - debits as negative values and credits as positive values OR 
  - debits as positive values and credits as negative values.



```
{
    "_id" : ObjectId("5e46eef3626be23800bbb040"),
    "acctId" : "[name].[institutionName].[accountType].[accountNumLast4]",
    "dataFile" : {
        "name" : "[name].[institutionName].[accountType].[accountNumLast4].csv"
    },
    "swapCreditDebitSign": false,
    "fieldToCol" : {
        "date" : {
            "col" : 2
        },
        "description" : {
            "col" : 3
        },
        "debit" : {
            "col" : 4,
            "parse" : "<0"
        },
        "credit" : {
            "col" : 4,
            "parse" : ">0"
        },
        "type" : {
            "col" : 5
        },
        "checkNumber" : {
            "col" : 7
        }
    }
}
```
