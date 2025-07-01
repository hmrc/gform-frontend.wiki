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
In gForms [radios](https://design-system.service.gov.uk/components/radios/) are defined using the [choice field](https://github.com/hmrc/gform-frontend/wiki/Field-properties#radios)

***

## Select
In gForms a [select](https://design-system.service.gov.uk/components/select/) can be added using a text input field with a format of [lookup / type ahead](https://github.com/hmrc/gform-frontend/wiki/Form-properties#acknowledgement-page).

***

## Summary list
In gForms [summary lists](https://design-system.service.gov.uk/components/summary-list/) are used in several ways as detailed below.
* To display a user's answers on a form Check Your Answers page prior to submitting the form. This can be configured on the form [summary page](https://github.com/hmrc/gform-frontend/wiki/Form-properties#summary-page-cya).
* To display a user's answers on a task Check Your Answers page prior to completing the task. This can be configured on the task [summary page](https://github.com/hmrc/gform-frontend/wiki/Components#task-list).
* To display a user's answers on a Check Your Answers page after adding an item in an add to list. This can be configured on the add to list [CYA page](https://github.com/hmrc/gform-frontend/wiki/Patterns#cyapage).
* To display a user's answers on a page in the form for the user to confirm/change the answers are correct. This can be added using a [Mini summary list](https://github.com/hmrc/gform-frontend/wiki/Field-properties#mini-summary-list) field.

***

## Table
In gForms a [table](https://design-system.service.gov.uk/components/table/) can be added using the [table](https://github.com/hmrc/gform-frontend/wiki/Field-properties#table) field.

***

## Task list
In gForms a [task list](https://design-system.service.gov.uk/components/task-list/) can be used to define a form rather than it being a linear user journey. A form defined as a [task list form](https://github.com/hmrc/gform-frontend/wiki/Form-properties#task-list) has a task list landing page from where the user can complete all of the required tasks in the form.

![image](https://github.com/user-attachments/assets/3b39d542-7270-4fa5-8590-757ec3a66ac4)

***

## Text input
In gForms [text input](https://design-system.service.gov.uk/components/text-input/) is defined using the [text type](https://github.com/hmrc/gform-frontend/wiki/Field-properties#text-entry)

***

## Textarea
In gForms a [textarea](https://design-system.service.gov.uk/components/text-input/) can be added to a [text input](https://github.com/hmrc/gform-frontend/wiki/Field-properties#textarea) with a format of text.

***

## Warning text
In gForms [warning text](https://design-system.service.gov.uk/components/warning-text/) is defined using the [information component](https://github.com/hmrc/gform-frontend/wiki/Field-properties#warning-text)

***
