# Design system patterns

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
The following properties are required for the add to list component
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| title | Text or expression or mixture of both | n/a | Title to be displayed on the add to list repeater page |
| description | Text or expression or mixture of both | n/a | Value to be displayed for each item in the summary list on the add to list repeater page |
| summaryName | Text or expression or mixture of both | n/a | Label to be displayed above summary list of items on the form summary / CYA page |
| summaryDescription | Text or expression or mixture of both | n/a | Value to be displayed for each item in the summary list on the form summary / CYA page |
| shortName | Text or expression or mixture of both | n/a | Label to be displayed above each item on the form summary / CYA page |
| addAnotherQuestion | Choice field object | n/a | Supports a choice field with horizontal Yes No or with choices defined as Yes No to be displayed vertically |
| pages | Page object | n/a | Add pages that are to be displayed in the add to list sequence of pages |

The following properties are also available for the add to list component
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| includeIf | Expression | n/a | Add an expression that will display the add to list component when true (e.g. ${1=1}) and not display it when false (e.g. ${1=2}) |
| presentationHint | invisiblePageTitle | page titles are displayed in CYA pages by default | Set this to hide the page titles in the form summary / CYA page. When this is set and there are multiple add to list items to display the add to list items will be displayed using summary cards |
| pageIdToDisplayAfterRemove | page id defined on page before add to list | n/a | This can be used to navigate a user to a page before add to list if they remove the only item in add to list. For example if a user has answered a question to add files, and then removes the only file they added it may be useful to direct the user back to the question so they can change it if required. |
| repeatsUntil | Expression | n/a | Add an expression that when true will stop the user from being able to add more items, the add another item will not display and clicking continue will take the user to the next page in the form. For example ${addAnotherItem.count = 10} will stop the user from adding more than 10 items |
| repeatsWhile | Expression | n/a | Add an expression that when true will loop the user to to add another item, the add another item will not display and clicking continue will take the user to first page in add to list. For example ${addAnotherItem.count <= 3} will force the user to add at least 3 items |
| defaultPage | Page object| No default page by default | An interstitial page that displays before the first page on the first item in add to list. See below for details. |
| cyaPage | Page object | No CYA page by default | A summary / CYA page that is displayed after all pages have been completed for an item. See below for details |

### defaultPage
The following property can be added to an add to list component to render a page that is shown when a user first starts to add items in an add to list. It is only shown once before the first item is added, but will be shown again if the last item in add to list is removed.
~~~ json
"defaultPage": {
  "title": "Add all the items for your request.",
  "fields": [
    {
      "id": "addAnticipatedTurnoverEvidence",
      "type": "info",
      "label": "",
      "infoText": "Add each item on the following pages one by one.",
      "infoType": "noformat"
    }
  ]
},
~~~

The following properties are also available for the cyaPage in an add to list component
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| caption | Text or expression or mixture of both | n/a | Add a caption to display on the page |
| includeIf | Expression | n/a | Add an expression that will display the page when true (e.g. ${1=1}) and not display it when false (e.g. ${1=2}) |
| continueLabel | Text or expression or mixture of both | Save and continue | Alter the text that is displayed on the green continue button |

### cyaPage
The following property can be added to an add to list component to render a check your answers summary page after each item is added.
~~~ json
"cyaPage": {
  "title": "Check your answers",
  "updateTitle": "Change your answers"
}
~~~

The following properties are also available for the cyaPage in an add to list component
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| noPIITitle | Text | n/a | Add text as an alternate to the **title** when the **title** contains PII |
| noPIIUpdateTitle | Text | n/a | Add text as an alternate to the **updateTitle** when the **updateTitle** contains PII |
| footer | Text or expression or mixture of both | n/a | Add text below the check your answers summary rows |
| continueLabel | Text or expression or mixture of both | Save and continue | Alter the text that is displayed on the green continue button |
| removeItemIf | expression | n/a | Add an expression that when the user clicks continue if the expression is true the add to list item is removed from the form |
| presentationHint | invisiblePageTitle | Page titles are displayed in the add to list CYA page by default | Set this to hide the page titles in the add to list CYA page |

***

## Address
In gForms an [address](https://design-system.service.gov.uk/patterns/addresses/) can be added in one of the following ways
* [Postcode lookup](https://github.com/hmrc/gform-frontend/wiki/Field-properties#postcode-lookup)
* [UK address](https://github.com/hmrc/gform-frontend/wiki/Field-properties#address)
* [Overseas address](https://github.com/hmrc/gform-frontend/wiki/Field-properties#overseas-address)

***

## Bank details
In gForms [bank details](https://design-system.service.gov.uk/patterns/bank-details/) can be added using the following templates
* [Free bank check (BARS level 1)](https://github.com/hmrc/gform-templates/blob/main/patterns/bank-account-validation-BARS-level-1(free).json)
* [Paid bank check for business account (BARS level 3)](https://github.com/hmrc/gform-templates/blob/main/patterns/business-bank-details-BARS-level-3.json)
* [Paid bank check for personal account (BARS level 3)](https://github.com/hmrc/gform-templates/blob/main/patterns/personal-bank-details-with-building-society-BARS-level-3.json)
* [Paid bank check for personal account - with building society accounts (BARS level 3)](https://github.com/hmrc/gform-templates/blob/main/patterns/personal-bank-details-without-building-society-BARS-level-3.json)
* [Overseas bank details - IBAN/SWIFT](https://github.com/hmrc/gform-templates/blob/main/patterns/overseas-bank-details.json)

***

## Dates
In gForms [dates](https://design-system.service.gov.uk/patterns/dates/) are defined using the [date](https://github.com/hmrc/gform-frontend/wiki/Field-properties#date) field

There is also the ability to define the following
* [Calendar date](https://github.com/hmrc/gform-frontend/wiki/Field-properties#calendar-date) - A date without a year e.g 6 April
* [Tax period date](https://github.com/hmrc/gform-frontend/wiki/Field-properties#tax-period-date) - A date without a day e.g April 2024

***

## Email addresses
In gForms [email addresses](https://design-system.service.gov.uk/patterns/email-addresses/) can be defined using atext field with format [email](https://github.com/hmrc/gform-frontend/wiki/Field-properties#email)

***

## National Insurance numbers
In gForms [National Insurance numbers](https://design-system.service.gov.uk/patterns/national-insurance-numbers/) can be defined using a text field with format [NINO](https://github.com/hmrc/gform-frontend/wiki/Field-properties#national-insurance-number-nino)

***

## Phone numbers
In gForms [Phone numbers](https://design-system.service.gov.uk/patterns/phone-numbers/) can be defined using a text field with format [telephone number](https://github.com/hmrc/gform-frontend/wiki/Field-properties#telephone-number)

***

# gForm patterns

## Agent delegated authority for client
In gForms we can check an agent has the following authorities for their client
* [PAYE authority with PAYE Reference](https://github.com/hmrc/gform-templates/blob/main/patterns/agent-delegated-paye-auth.json)
* VAT authority with VAT registration number

***