## Character count
In gForms the [character count](https://design-system.service.gov.uk/components/character-count/) can be applied to a [textarea](https://github.com/hmrc/gform-frontend/wiki/Field-properties#textarea)

***

## Checkboxes
In gForms [checkboxes](https://design-system.service.gov.uk/components/checkboxes/) are defined using the [choice field](https://github.com/hmrc/gform-frontend/wiki/Field-properties#checkboxes)

***

## Date input
In gForms a [date input](https://design-system.service.gov.uk/components/date-input/) is defined using the [date field](https://github.com/hmrc/gform-frontend/wiki/Field-properties#date)

There is also the ability to define the following
* [Calendar date](https://github.com/hmrc/gform-frontend/wiki/Field-properties#calendar-date) - A date without a year e.g 6 April
* [Tax period date](https://github.com/hmrc/gform-frontend/wiki/Field-properties#tax-period-date) - A date without a day e.g April 2024

***

## Details
In gForms [details](https://design-system.service.gov.uk/components/details/) information is defined using the [information component](In gForms dates are defined using the [information component](https://github.com/hmrc/gform-frontend/wiki/Field-properties#details)

***

## Error message
In gForms an [error message](https://design-system.service.gov.uk/components/error-message/) can be added to any entry [field](https://github.com/hmrc/gform-frontend/wiki/Field-properties) with the **errorMessage** property. 
* The error added to a field will show for any type of an error so really should only be added to a choice component as there is only 1 error that can occur for a choice (choice has not been selected)
* For other fields the error message should not be defined and standard gForm error messages will be output. The **errorShortName** and **errorShortNameStart** can be used to tailor these standard error messages with the context of what the error relates to 

If bespoke error messages are required then the validators property can be added to any field along with error messages to get a bespoke set of errors.
~~~ json
{
  "id": "weeksClaiming",
  "label": "How many weeks are you claiming for?",
  "type": "text",
  "format": "positiveWholeNumber",
  "validators": [
    {
      "validIf": "${weeksClaimingSNCPFor < 13}",
      "errorMessage": "You cannot claim for more than 12 weeks"
    },
    {
      "validIf": "${weeksClaimingSNCPFor > 0}",
      "errorMessage": "You cannot claim for less than 1 week"
    }
  ]
}
~~~ 
***

## Fieldset
In gForms a [fieldset](https://design-system.service.gov.uk/components/fieldset/) is used for the [address field](https://github.com/hmrc/gform-frontend/wiki/Field-properties#address)
***

## File upload
In gForms a [file upload](https://design-system.service.gov.uk/components/file-upload/) for a single file or multiple file upload can be added using the [file field](https://github.com/hmrc/gform-frontend/wiki/Field-properties#file)

***

## Inset text
In gForms [inset text](https://design-system.service.gov.uk/components/inset-text/) is defined using the [information field](https://github.com/hmrc/gform-frontend/wiki/Field-properties#inset-text)

***

## Phase banner
In gForms a [phase banner](https://design-system.service.gov.uk/components/phase-banner/) is displayed at the top of each page and by default this is <strong>beta</strong>. The panel can be configured in the [form definition](https://github.com/hmrc/gform-frontend/wiki/Form-properties#form-definition) using the <strong>developmentPhase</strong> property.

***

## Panel
In gForms a [panel](https://design-system.service.gov.uk/components/panel/) is displayed when a form has been submitted. The panel can be configured in the [acknowledgment page](https://github.com/hmrc/gform-frontend/wiki/Form-properties#acknowledgement-page)

***

## Radios
In gForms radios are defined using the [choice field](https://github.com/hmrc/gform-frontend/wiki/Field-properties#radios)

***

## Select
In gForms a [select](https://design-system.service.gov.uk/components/select/) can be added using a text input field with a format of [lookup / type ahead](https://github.com/hmrc/gform-frontend/wiki/Form-properties#acknowledgement-page).

***

## Summary list


***

## Table


***

## Task list


***

## Text input
In gForms text input is defined using the [text type](https://github.com/hmrc/gform-frontend/wiki/Field-properties#text-entry)

***

## Textarea
In gForms a [textarea](https://github.com/hmrc/gform-frontend/wiki/Field-properties#textarea) can be added as a text field

***

## Warning text
In gForms warning text is defined using the [information component](https://github.com/hmrc/gform-frontend/wiki/Field-properties#warning-text)

***
