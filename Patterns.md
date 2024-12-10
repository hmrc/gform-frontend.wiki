## Add to a list

~~~ json
{
  "type": "addToList",
  "title": "Items added",
  "shortName": "Item $n",
  "summaryName": "Items",
  "description": "${itemName}",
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
## Task list
## Address
The patterns for address can be found on the following links
* [Postcode lookup](https://github.com/hmrc/gform-frontend/wiki/Field-properties#postcode-lookup)
* [UK address](https://github.com/hmrc/gform-frontend/wiki/Field-properties#address)
* [Overseas address](https://github.com/hmrc/gform-frontend/wiki/Field-properties#overseas-address)
## Bank details
We have patterns for capturing bank details for the following
* [Free bank check (BARS level 1)](https://github.com/hmrc/gform-templates/blob/main/patterns/bank-account-validation-BARS-level-1(free).json)
* [Paid bank check for business account (BARS level 3)](https://github.com/hmrc/gform-templates/blob/main/patterns/business-bank-details-BARS-level-3.json)
* [Paid bank check for personal account (BARS level 3)](https://github.com/hmrc/gform-templates/blob/main/patterns/personal-bank-details-with-building-society-BARS-level-3.json)
* [Paid bank check for personal account - with building society accounts (BARS level 3)](https://github.com/hmrc/gform-templates/blob/main/patterns/personal-bank-details-without-building-society-BARS-level-3.json)
* [Overseas bank details - IBAN/SWIFT](https://github.com/hmrc/gform-templates/blob/main/patterns/overseas-bank-details.json)
## Dates
## Email addresses
## National Insurance numbers
## Phone numbers