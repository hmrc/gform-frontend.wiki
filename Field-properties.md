## Address
### Postcode Lookup
The following field can be used to add postcode lookup fields with only the mandatory properties.
~~~ json
{
  "id": "address",
  "type": "postcodeLookup"
}
~~~
The following field can be used to add an address field with all properties.
~~~ json
{
  "id": "address",
  "type": "postcodeLookup",
  "label": "Business address",
  "shortName": "Address",
  "chooseAddressLabel": "Choose the registered address",
  "confirmAddressLabel": "Confirm the registered address",
  "notPII": true,
  "errorShortName": "registered business address",
  "errorShortNameStart": "Registered business address"
}
~~~
The following properties are available for the address component
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| label | Text or expression or mixture of both | n/a | Only used to display on summary (CYA) page |
| shortName | Text or expression or mixture of both | n/a | Set a shortName if the address needs a different label to display on the summary (CYA) page |
| chooseAddressLabel | Text or expression or mixture of both | n/a | Set an alternate to standard label 'Choose address' when selecting address from a list |
| confirmAddressLabel | Text or expression or mixture of both | n/a | Set an alternate to standard label 'Review and confirm the address' when confirming the address |
| notPII| true or false| false | Set to true to allow fields that are not PII to be used in smart strings within page titles and error messages |
| errorShortName | Text or expression or mixture of both | n/a | Add if the standard error messages need enhancing, only used when entering an address manually |
| errorShortNameStart | Text or expression or mixture of both | n/a | Add if the standard error messages need enhancing, only used when entering an address manually |

[View documentation on what expressions can be used with postcode lookup](https://github.com/hmrc/gform-frontend/wiki/Expressions-and-functions#postcode-lookup-expressions)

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
  "countyDisplayed": true,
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

[View documentation on what expressions can be used with addresses](https://github.com/hmrc/gform-frontend/wiki/Expressions-and-functions#address-expressions)

### Overseas address
The following field can be used to add an overseaAddress field with only the mandatory properties.
~~~ json
{
  "id": "address",
  "type": "overseasAddress"
}
~~~
The following field can be used to add an address field with all properties.
~~~ json
{
  "id": "address",
  "type": "overseasAddress"
  "label": "Business address",
  "shortName": "Address",
  "line2Mandatory": false,
  "cityMandatory": true,
  "postcodeMandatory": false,
  "countryDisplayed": true,
  "countryLookup": true,
  "helpText": "Enter the address that is on companies house",
  "notPII": true,
  "errorShortName": "registered business address",
  "errorShortNameStart": "Registered business address",
  "selectionCriteria": [
    {
      "column": "Region",
      "value": [
        "2",
        "3",
        "4",
        "5"
      ]
    }
  ]
}
~~~
The following properties are available for the address component
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| line2Mandatory | true or false | false | Set to true to make line2 mandatory for the address |
| cityMandatory | true or false | true | Set to false to make city optional for the address |
| postcodeMandatory | true or false | false | Set to true to make postcode mandatory for the address |
| countryDisplayed | true or false | true | Set to false to hide country field for the address |
| countryLookup | true or false | true | Set to false to turn off the country type ahead for the address |
| label | Text or expression or mixture of both | n/a | Set a label if the address needs a different label to the page title |
| shortName | Text or expression or mixture of both | n/a | Set a shortName if the address needs a different label to display on the summary (CYA) page |
| helpText| Text or expression or mixture of both | n/a | Add help text for the user |
| notPII| true or false| false | Set to true to allow fields that are not PII to be used in smart strings within page titles and error messages |
| errorShortName | Text or expression or mixture of both | n/a | Add if the standard error messages need enhancing |
| errorShortNameStart | Text or expression or mixture of both | n/a | Add if the standard error messages need enhancing |
| selectionCriteria | List of values to determine which countries are in the type ahead | n/a | Use to only list specific countries (e.g EU or non EU countries, include UK or hide UK) |

[View documentation on what expressions can be used with overseas addresses](https://github.com/hmrc/gform-frontend/wiki/Expressions-and-functions#overseas-address-expressions)

***

## Choices
A choice component can be added to a page to present radio buttons or checkboxes.
### Radios
The following field can be used to add horizontal 'Yes' & 'No' radios.
~~~ json
{
  "id": "radioChoice",
  "type": "choice",
  "format": "yesno",
  "errorMessage": "Select yes to confirm"
}
~~~

The following field can be used to add vertical 'Yes' & 'No' radios. The radios can be changed or additional radios can be added.
~~~ json
{
  "id": "radioChoice",
  "type": "choice",
  "choice": [
    "Yes",
    "No"
  ],
  "errorMessage": "Select yes to confirm"
}
~~~

### Checkboxes
The following field can be used to add checkboxes. The checkboxes can be changed or additional checkboxes can be added.
~~~ json
{
  "id": "checkboxChoice",
  "type": "choice",
  "multivalue": true,
  "choice": [
    "One",
    "Two"
  ],
  "errorMessage": "Select how many you had"
}
~~~

### Revealing choice
The following field can be used to add revealing fields for radios or checkboxes. The choices can be changed or additional choices can be added.
~~~ json
{
  "id": "radioChoice",
  "type": "revealingChoice",
  "choices": [
    "Yes",
    "No"
  ],
  "errorMessage": "Select how many you had",
  "revealingFields": [
    [
      {
        "id": "revealedField",
        "type": "text",
        "format": "text",
        "label": "Revealed field"
      }
    ],
    []
  ]
}
~~~

The following properties are required for a choice component.
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| errorMessage | Text or expression or mixture of both | n/a | Standard gForm errors do not work for choices so an errorMessage must always be added for  he error when a user does not select a choice when continuing |

In addition to the above properties for a choice component, the following properties are available.
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| helpText| Text or expression or mixture of both | n/a | Add help text for the user. For a lot of formats (e.g UTRs and NINOs) there is standard help text and this property does not need to be provided unless you want to override the standard help text. |
| hideChoicesSelected | Boolean | false | Add this to a choice in add to list so that a choice can only be selected once and is no longer available when adding the next item in the list |
| whenOnlyOneChoiceRemains | Info component object | Not set | With hideChoicesSelected set to true, displays an info component instead of the choice input when exactly one option remains. The remaining option's original value is submitted automatically through a hidden input. If omitted, the existing choice-input behaviour is unchanged. |
| hint | Text or expression or mixture of both | n/a | This can be added against each choice to further describe what the choice is |
| label | Text or expression or mixture of both | n/a | A label is required for the choice if there are multiple fields on the page |
| labelSize | m, l or xl | m | Bolds the label on the field against the choice if there is a specific field label |
| summaryValue | Text or expression or mixture of both | n/a | Add this to display a different value in the summary / CYA page than the value of the actual choice (e.g. "${auth.email}" rather than "To ${auth.email}" |
| value | Text or expression or mixture of both | index | This can be added against each choice when the index may not reflect the actual choice selected. For example when the choices can change (e.g. choices have includeIfs) the the indexes are not static so a value should be added so that the correct choice remains selected if choices change |
***

### Showing information when one choice remains

Add `whenOnlyOneChoiceRemains` to a choice component in an Add to List journey:

~~~ json
{
  "id": "typeOfVehicle",
  "type": "choice",
  "label": "What type of vehicle are you bringing to the UK?",
  "choices": [
    "Car",
    "Motorcycle",
    "Van"
  ],
  "hideChoicesSelected": true,
  "errorMessage": "Select a type of vehicle",
  "whenOnlyOneChoiceRemains": {
    "id": "remainingVehicleInfo",
    "type": "info",
    "label": "",
    "infoType": "noformat",
    "infoText": "The remaining vehicle type is ${lastOption(typeOfVehicle)}."
  }
}
~~~

When exactly one option remains, the page displays the configured information instead of the choice input. The remaining option's original value is still submitted automatically.

`whenOnlyOneChoiceRemains` requires `hideChoicesSelected: true` and must contain an info component.

Use `lastOption(fieldId)` to display the remaining option's label. Continue to use `noMoreChoices(fieldId)` to control when the Add to List journey should stop because no options remain.

***

## Dates
### Date
The following field can be used to add a date field where a user enters a day, month and year.
~~~ json
{
  "id": "dateField",
  "type": "date"
}
~~~

### Calendar date
The following field can be used to add a calendar date field where a user enters a day and month without a year.
~~~ json
{
  "id": "dateField",
  "type": "calendarDate"
}
~~~

### Tax period date
The following field can be used to add a tax period date field where a user enters a month and a year without a day.
~~~ json
{
  "id": "dateField",
  "type": "taxPeriodDate"
}
~~~

The following properties are available for the date components
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| errorShortName | Text or expression or mixture of both | n/a | Add if the standard error messages need enhancing |
| errorShortNameStart | Text or expression or mixture of both | n/a | Add if the standard error messages need enhancing |
| format | Text | n/a | Add validation of the date<br>before [date] - validates that the date entered is before a date or other date field<br>after [date] - validates that the date entered is after a date or other date field<br><br> days can be added or subtracted to/form the date and multiple formats can be added (e.g. "before today +1, after ${anotherDate}") |
| helpText| Text or expression or mixture of both | n/a | Add help text for the user |
| label | Text or expression or mixture of both | n/a | Set a label if the date field needs a different label to the page title |
| labelSize | m, l or xl | m | Bolds the label on the field against the choice if there is a specific field label |
| notPII| true or false| false | Set to true to allow fields that are not PII to be used in smart strings within page titles and error messages |
| shortName | Text or expression or mixture of both | n/a | Set a shortName if the date field needs a different label to display on the summary (CYA) page |
***

## File
A file component can be added to a form for users to be able to upload file attachments.
### Single file
The following field can be used to add a single file upload.
~~~ json
{
  "id": "uploadFile",
  "type": "file"
}
~~~
### Multiple file
The following field can be used to add a multiple file upload.
~~~ json
{
  "id": "uploadFile",
  "type": "multiFile"
}
~~~
***

## Information
The information component can be used to put content on pages for user guidance.
### Paragraph
The following field can be used to add information as a standard paragraph
~~~ json
{
  "id": "paragraphInfo",
  "type": "info",
  "label": "",
  "infoText": "Enter the details of your request",
  "infoType": "noformat"
}
~~~
### Details
The following field can be used to add information as a standard paragraph
~~~ json
{
  "id": "detailsInfo",
  "type": "info",
  "label": "Help with nationality",
  "infoText": "We need to know your nationality so we can work out which elections you’re entitled to vote in.",
  "infoType": "long"
}
~~~
### Inset text
The following field can be used to add information as an inset
~~~ json
{
  "id": "standardInfo",
  "type": "info",
  "label": "",
  "infoText": "We need to know your nationality so we can work out which elections you’re entitled to vote in.",
  "infoType": "standard"
}
~~~
### Warning text
The following field can be used to add information as a warning text
~~~ json
{
  "id": "standardInfo",
  "type": "info",
  "label": "",
  "infoText": "You can be fined up to £5,000 if you do not register.",
  "infoType": "important"
}
~~~
### Print acknowledgement PDF link
The following field can be used to add a print acknowledgement PDF link
~~~ json
{
  "id": "pdfDownload",
  "type": "info",
  "label": "Print or save your State Aid Notification and answers (opens in new tab)",
  "labelSize": "m",
  "infoText": "<p><abbr title='Portable Document Format'>PDF</abbr>, under 100KB</p><p>This file includes your State Aid notification, and your submitted answers.</p>",
  "infoType": "pdflink"
}
~~~
***

## Mini summary list

***

## Table

***

## Text input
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
| format| Text or expression or mixture of both | n/a | Number of characters a user can enter can be controlled by adding (min,max) after the format, e.g format(3,15) for between 3 and 15 characters |
| label | Text or expression or mixture of both | n/a | Set a label if the address needs a different label to the page title |
| labelSize | xs, s, m, l or xl | xs | Set a different label size for a field label |
| displayWidth | xs, s, m, l, xl or xxl | dynamic - depends on format | Set a different display width for the field  |
| shortName | Text or expression or mixture of both | n/a | Set a shortName if the address needs a different label to display on the summary (CYA) page |
| helpText| Text or expression or mixture of both | n/a | Add help text for the user. For a lot of formats (e.g UTRs and NINOs) there is standard help text and this property does not need to be provided unless you want to override the standard help text. |
| extraLetterSpacing | true or false | false | Set to true to style the input's text to visually separate each character  |
| mandatory | true or false | true | Set to false to make a field optional |
| toUpperCase | true or false | false | Set to true to convert the text entered by user to uppercase |
| removeSpaces | true or false | false | Set to true to remove ordinary spaces from the field's entered value when it is processed. This is not specific to textareas or the text format. For example, `AB 12 34` becomes `AB1234`. Tabs and other whitespace characters are not removed. |
| prefix | Text | n/a | Set a prefix when there’s a commonly understood symbol or abbreviation for the type of information you’re asking for |
| suffix | Text  | n/a | Set a suffix when there’s a commonly understood symbol or abbreviation for the type of information you’re asking for |
| notPII | true or false | false | Set to true to allow fields that are not PII to be used in smart strings within page titles and error messages |
| errorShortName | Text or expression or mixture of both | n/a | Add if the standard error messages need enhancing |
| errorShortNameStart | Text or expression or mixture of both | n/a | Add if the standard error messages need enhancing |
| errorMessage | Text or expression or mixture of both | n/a | Add if the standard error messages don't work and only 1 error required |
| multiline | true or false | false | Set to true to make a text field a textarea with multiple lines |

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
In addition to the properties for a text component, the following properties are available for the textarea (text component defined as multiline)
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| rows | Number of rows to display | 5 | Number of rows to display for the textarea if the default of 5 is too few lines or too many lines |
| displayCharCount | true or false | true | Set to false if the character count should not be displayed to the user e.g for an address entry |
| dataThreshold | 0-100 | 0 | Set a percentage when the character count should be displayed to the user e.g 25 will display character count when user has typed 250 characters in a textarea that allows 1000 characters |

### Amount
The sterling format can be used to capture amounts with a £ prefix in the field.

The following format can be added to a text input to capture a sterling amount.
~~~ json
{
  "id": "amount",
  "type": "text",
  "format": "sterling"
}
~~~
The following format can be added to a text input to capture a positive sterling amount i.e.£0 or more and no negative amounts.
~~~ json
{
  "id": "amount",
  "type": "text",
  "format": "positiveSterling"
}
~~~
The following format can be added to a text input to capture a whole positive sterling amount i.e. £0 or more and no pence.
~~~ json
{
  "id": "amount",
  "type": "text",
  "format": "positiveWholeSterling"
}
~~~
### Bank account number
The ukBankAccountNumber format can be used to capture a bank account number.
~~~ json
{
  "id": "accountNumber",
  "type": "text",
  "format": "ukBankAccountNumber"
}
~~~ 
### Bank sort code
The ukSortCode format can be used to capture a bank sort code.
~~~ json
{
  "id": "sortCode",
  "type": "text",
  "format": "ukSortCode"
}
~~~ 
### Corporation Tax Unique Taxpayer Reference (UTR)
The ctUtr format can be used to capture a Corporation Tax UTR.
~~~ json
{
  "id": "utr",
  "type": "text",
  "format": "ctUtr"
}
~~~ 
**This format will display the following help text by default**
> This is 10 numbers, for example 1234567890. It will be on tax returns and other letters about Corporation Tax. It may be called 'reference', 'UTR' or 'official use'.
### Economic Operators Registration and Identification (EORI)
### Email
### Lookup / Type ahead
The lookup format can be used to allow a user to select a value from a long list

The lookup(country) format can be added to a text input to select a country.
~~~ json
{
  "id": "country",
  "type": "text",
  "format": "lookup(country)"
}
~~~
| Lookup type | Description |
| ----------- | ----------- |
| agentComplaintCategories | Use lookup(agentComplaintCategories) to add type ahead for category of complaint for 'Complain about HMRC as an agent' form |
| country | Use lookup(country) to add type ahead for country |
| currency | Use lookup(currency) to add type ahead for currency |
| localAuthority | Use lookup(localAuthority) to add type ahead for local authorites |
| port | Use lookup(port) to add type ahead for ports |
| sicCode | Use lookup(sicCode) to add type ahead for SIC codes |
| sdltReliefType | Use lookup(sdltReliefType) to add type ahead for relief codes in 'Apply for a refund of Stamp Duty Land Tax' form |

> **The rows to display in a lookup / type ahead can be filtered like in the following example where only countries in Region 3 (European Union) are available**
> ~~~ json
> "selectionCriteria": [
>   {
>     "column": "Region",
>     "value": [
>       "3"
>     ]
>   }
> ]
> ~~~
### National Insurance number (NINO)
The nino format can be used to capture a NINO.
~~~ json
{
  "id": "nino",
  "type": "text",
  "format": "nino"
}
~~~ 
**This format will display the following help text by default**
> It’s on your National Insurance card, benefit letter, payslip or P60. For example, 'QQ 12 34 56 C'.
### Number
The number format can be used to capture numbers in a field. By default numbers have 2 decimal places

The following format can be added to a text input to capture a number.
~~~ json
{
  "id": "number",
  "type": "text",
  "format": "number"
}
~~~

> The format can include the amount of numbers and decimals to display like below.
> ~~~ json
> {
>   "id": "number",
>   "type": "text",
>   "format": "number(3,4)"
> }
> ~~~

The following format can be added to a text input to capture a positive number i.e. 0 or more and no negative amounts.
~~~ json
{
  "id": "number",
  "type": "text",
  "format": "positiveNumber"
}
~~~
The following format can be added to a text input to capture a whole positive number i.e. 0 or more and no decimals.
~~~ json
{
  "id": "amount",
  "type": "text",
  "format": "positiveWholeNumber"
}
~~~
The following format can be added to a text input to capture a year. 4 numerals, no decimals.
~~~ json
{
  "id": "amount",
  "type": "text",
  "format": "year",
  "prefix": "6 April "
}
~~~
### PAYE Reference
The payeReference format can be used to capture a PAYE reference (tax district and PAYE number).
~~~ json
{
  "id": "payeRef",
  "type": "text",
  "format": "payeReference"
}
~~~ 
**This format will display the following help text by default**
> This is a 3 digit tax office number, a forward slash, and a tax office employer reference, like 123/AB456. It may be called 'Employer PAYE reference' or 'PAYE reference'. It will be on letters from HMRC about PAYE.
### Reference number
The referenceNumber format can be used to capture reference numbers. It avoids reference numbers being rendered with commas as if they were actual numbers.

The minimum and maximum numbers must be defined
~~~ json
{
  "id": "reference",
  "type": "text",
  "format": "referenceNumber(5,10)"
}
~~~
### Self Assessment Unique Taxpayer Reference (UTR)
The saUtr format can be used to capture a Self Assessment UTR.
~~~ json
{
  "id": "utr",
  "type": "text",
  "format": "saUtr"
}
~~~ 
**This format will display the following help text by default**
> This is 10 numbers, for example 1234567890. It will be on tax returns and other letters about Self Assessment. It may be called 'reference', 'UTR' or 'official use'.
### Telephone number
The telephoneNumber format can be used to capture a telephone number.
~~~ json
{
  "id": "phone",
  "type": "text",
  "format": "telephoneNumber"
}
~~~ 
**This format will display the following help text by default**
> For international numbers include the country code.
### VAT registration number
The ukVrn format can be used to capture a UK VAT Registration Number (VRN).
~~~ json
{
  "id": "vatNumber",
  "type": "text",
  "format": "ukVrn"
}
~~~ 
**This format will display the following help text by default**
> This is 9 numbers, sometimes with 'GB' at the start, for example 123456789 or GB123456789. It's on the VAT registration certificate.

***