## Add to a list
The following component can be added as a field in a form to render an add to a list sequence of pages.
~~~ json
{
  "type": "addToList",
  "title": "Items added",
  "description": "${itemName}",
  "summaryName": "Items",
  "shortName": "Item $n",
  "summaryDescription": "Item $n",
  "addAnotherQuestion": {
    "id": "addAnotherItem",
    "type": "choice",
    "label": "Do you want to add another item?",
    "format": "yesno",
    "errorMessage": "Select yes if you want to add another item"
  },
  "pages": [
    {
      "title": "What is the name of the item?",
      "fields": [
        {
          "id": "itemName",
          "type": "text",
          "format": "text"
        }
      ]
    }
  ]
}
~~~
The following properties are available for the address component
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| title | Text or expression or mixture of both | n/a | Title to be displayed on the add to list repeater page |
| description | Text or expression or mixture of both | n/a | Value to be displayed for each item in the summary list on the add to list repeater page |
| summaryName | Text or expression or mixture of both | n/a | Label to be displayed above summary list of items on the form summary / CYA page |
| summaryDescription | Text or expression or mixture of both | n/a | Value to be displayed for each item in the summary list on the form summary / CYA page |
| shortName | Text or expression or mixture of both | n/a | Label to be displayed above each item on the form summary / CYA page |
| addAnotherQuestion | Choice field object | n/a | Supports a choice field with horizontal Yes No or with choices defined as Yes No to be displayed vertically |
| pages | Page object | n/a | Add pages that are to be displayed in the add to list sequence of pages |

The following properties are also available for the address component
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| includeIf | tbd | tbd | tbd |
| presentationHint | tbd | tbd | tbd |
| pageIdToDisplayAfterRemove | tbd | tbd | tbd |
| repeatsUntil | tbd | tbd | tbd |
| repeatsWhile | tbd | tbd | tbd |
| defaultPage | tbd | tbd | tbd |
| cyaPage | tbd | tbd | tbd |


~~~
## Task list
## Address
The patterns for address can be found on the following links
* [Postcode lookup](https://github.com/hmrc/gform-frontend/wiki/Field-properties#postcode-lookup)
* [UK address](https://github.com/hmrc/gform-frontend/wiki/Field-properties#address)
* [Overseas address](https://github.com/hmrc/gform-frontend/wiki/Field-properties#overseas-address)
## Bank details
There are patterns for capturing bank details for the following
* [Free bank check (BARS level 1)](https://github.com/hmrc/gform-templates/blob/main/patterns/bank-account-validation-BARS-level-1(free).json)
* [Paid bank check for business account (BARS level 3)](https://github.com/hmrc/gform-templates/blob/main/patterns/business-bank-details-BARS-level-3.json)
* [Paid bank check for personal account (BARS level 3)](https://github.com/hmrc/gform-templates/blob/main/patterns/personal-bank-details-with-building-society-BARS-level-3.json)
* [Paid bank check for personal account - with building society accounts (BARS level 3)](https://github.com/hmrc/gform-templates/blob/main/patterns/personal-bank-details-without-building-society-BARS-level-3.json)
* [Overseas bank details - IBAN/SWIFT](https://github.com/hmrc/gform-templates/blob/main/patterns/overseas-bank-details.json)
## Dates
## Email addresses
## National Insurance numbers
## Phone numbers