## Address
### UK address
The following field can be used to add an address field with only the mandatory properties.
~~~ json
{
  "id": "address",
  "type": "address"
}
~~~
The following field can be used to add an address field with all properties.
~~~ json
{
  "id": "address",
  "type": "address"
  "label": "Business address",
  "shortName": "Address",
  "helpText": "Enter the address that is on companies house",
  "notPII": true,
  "errorShortName": "registered business address",
  "errorShortNameStart": "Registered business address"
}
~~~
The following properties are available for the address component
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| countyDisplayed | true or false| false | Set to true to display the county field for an address |
| label | Text or expression or mixture of both | n/a | Set a label if the address needs a different label to the page title |
| shortName | Text or expression or mixture of both | n/a | Set a shortName if the address needs a different label to display on the summary (CYA) page |
| helpText| Text or expression or mixture of both | n/a | Add help text for the user |
| notPII| true or false| false | Set to true to allow fields that are not PII to be used in smart strings within page titles and error messages |
| errorShortName | Text or expression or mixture of both | n/a | Add if the standard error messages need enhancing |
| errorShortNameStart | Text or expression or mixture of both | n/a | Add if the standard error messages need enhancing |

[View documentation on what expressions can be used with addresses](https://github.com/hmrc/gform-frontend/wiki/Expressions#address-expressions)

### Overseas address
### Postcode Lookup

## Dates
### Date
### Calendar date
### Tax period date

## Information
### Details
### Inset text
### Warning text

## Text input
### Amount
### Bank account number
### Bank sort code
### Corporation Tax UTR
### Economic Operators Registration and Identification (EORI)
### Email
### National Insurance number (NINO)
### Number
### PAYE Reference
### Reference number
### Self Assessment UTR
### Telephone number
## Text
### Text entry
The following field can be used to add a text field with only the mandatory properties.
~~~ json
{
  "id": "textEntry",
  "type": "text",
  "format": "text"
}
~~~
The format can be set to shortText to restrict text entry to alphanumerics, ampersands, hyphens, spaces and apostrophes
~~~ json
{
  "id": "textEntry",
  "type": "text",
  "format": "shortText"
}
~~~
The following properties are available for the text component
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| format| Text or expression or mixture of both | n/a | Number of characters a user can enter can be controlled by adding (min,max) after the format, e.g shortName(3,15) for between 3 and 15 characters |
| label | Text or expression or mixture of both | n/a | Set a label if the address needs a different label to the page title |
| shortName | Text or expression or mixture of both | n/a | Set a shortName if the address needs a different label to display on the summary (CYA) page |
| helpText| Text or expression or mixture of both | n/a | Add help text for the user |
| errorShortName | Text or expression or mixture of both | n/a | Add if the standard error messages need enhancing |
| errorShortNameStart | Text or expression or mixture of both | n/a | Add if the standard error messages need enhancing |
### Textarea
The following field can be used to add a textarea field with only the mandatory properties.
~~~ json
{
  "id": "textEntry",
  "type": "text",
  "format": "text",
  "multiline": true
}
~~~
### Type ahead
### VAT registration number
