## Expressions

### Address expressions
| Expression | Details | Example |
| ----------- | ----------- | ----------- |
| = | Check the text content of the address, for example check if a postcode in Northern Ireland | substring(addressNI.postcode,0,2)&nbsp;=&nbsp;'BT' |

***

### Overseas address expressions
| Expression | Details | Example |
| ----------- | ----------- | ----------- |
| = | Check the text content of the address, for example validate United Kingdom was not entered as country for an overseas address | address.country&nbsp;!=&nbsp;'United&nbsp;Kingdom' |

***

### Postcode lookup expressions
| Expression | Details | Example |
| ----------- | ----------- | ----------- |
| = | Check the text content of the address, for example check if a postcode in Northern Ireland | substring(addressNI.postcode,0,2)&nbsp;=&nbsp;'BT' |

***

### Date expressions
| Expression | Returns | Details | Example |
| ----------- | ----------- | ----------- | ----------- |
| after | Boolean | Used to check if a date is after another date, or a fixed date. The +/- d, m and y delta can be applied to the expression | ${endDate&nbsp;after&nbsp;startDate}<br><br>${endDate&nbsp;after&nbsp;startDate&nbsp;+1y} |
| before | Boolean | Used to check if a date is before another date, or a fixed date. The +/- d, m and y delta can be applied to the expression | ${startDate&nbsp;before&nbsp;'31122024'}<br><br>${startDate&nbsp;before&nbsp;endDate&nbsp;-1m} |


***

### Form expressions
| Expression| Details | Example |
| ----------- | ----------- | ----------- |
| form.id | This is a legacy expression and should not be used in forms. It can be used as part of a url to generate a link | /submissions/sign-out/${form.id}. The expression ${link.signOut} should be used in new forms |
| form.lang | Returns the language the user is completing the form in and could be used to ask specific questions to Welsh users | "includeIf": "${form.lang = 'cy'}" |
| form.phase.is.instructionPDF | This is a special expression used on sections/pages to have a hidden page (from user completing form) that will be used to generate a bespoke section in an instruction pdf that will only be seen by operators | "includeIf": "${form.phase.is.instructionPDF}" |
| form.startDate | This will return the date that the user started a form. Useful to know if the user started a form in a previous tax year and therefore the user needs to select which tax year their form relates to. | "includeIf": "taxYear(form.startDate) != taxYear(TODAY)" |
| form.submissionReference | Allows for replaying of the submission reference to the user in places other than the green banner on the acknowledgement page | Payment reference - ${form.submissionReference} |
| link.download | Allows for a link to download a template that is being hosted by gForms. The template must be added by engineering team for this to work | \[download an Excel (XLSX) spreadsheet template](${link.download.CIS304-partnership-template.xlsx}) |
| link.newSession | Allows for a link to be created for a user to be taken to the start of a form and sign in again. Useful where a user may be signed into the incorrect account. | "redirectUrl": "${link.newSession}" |
| link.newForm | Allows for a link to be created for a user to begin the form again. Useful where a user may want to restart the form. | "redirectUrl": "${link.newForm}" |
| link.{pageId} | Allows for a link or choice to redirect the user to a page earlier in the form. The property **id** must be added to the section or page where the link is going to direct the user to | "redirectUrl": "${link.bankDetails}" |
| link.printAcknowledgementPdf | Allows for a link to open the PDF of a user's answers in the form after it has been submitted. Should only be used on acknowledgement page. | \[Print or save a PDF copy of your form](${link.printAcknowledgementPdf}) |
| link.printSummaryPdf | Allows for a link to open the PDF of a user's answers in the form prior to submitting the form. Should only be used on CYA/summary page. | \[Print or save a PDF copy of your form](${link.printSummaryPdf }) |
| link.printSectionPdf | Allows for a link to download the PDF of a given print section's configured answers. | \[Download and print your form](${link.printSectionPdf }) |
| link.summaryPage | Allows for a link for the user to return to the summary page and change their answers. This is for usage with a print section. | \[Change your answers](${link.summaryPage }) |
| link.signOut | Allows for a link to be created for a user to be signed out of the form. Useful where a user may not be eligible for the form and to give an option for them to sign out. | [SIgn out](${link.signOut }) |
| link.'{url}' | Allows for a user to be redirected to a different URL. Useful if a user accesses a form that must be accessed from a digital service | You must access this form from the \[Economic Crime Levy service](${link.'https://<area>www.gov.uk/guidance/manage-economic-crime-levy'}) |
***

### Numerical expressions
| Operator | Returns |Details | Example |
| ----------- | ----------- | ----------- | ----------- |
| + | Number | Use to add 2 numbers together | ${tax20Percent + tax40Percent} |
| - | Number | Use to subtract 1 number from another number | "profit": "revenue - costs" |
| * | Number | Use to multiply 2 numbers | ${netAmount * 1.2} |
| / | Number | Use to divide 1 number by another. Care must be taken to never divide by zero as this will return an error | "costPerEmployee": "totalCost / numberEmployees" |
| = | Boolean | Use to check if the value of a number is equal to another number or a constant | "includeIf": "${valueEntered = 1000} |
| != | Boolean | Use to check if the value of a number is not equal to another number or a constant | "includeIf": "${totalCost != amountEntered.sum} |
| > | Boolean | Use to check if the value of a number is greater than another number or a constant | "includeIf": "${valueEntered > 1000} |
| < | Boolean | Use to check if the value of a number is less than another number or a constant | "includeIf": "${amountEntered.sum < totalCost} |
| >= | Boolean | Use to check if the value of a number is greater than or equal to another number or a constant | "includeIf": "${valueEntered >= 1000} |
| <= | Boolean | Use to check if the value of a number is less than or equal to another number or a constant | "includeIf": "${amountEntered.sum <= totalCost} |

***

### Text expressions
| Operator | Returns |Details | Example |
| ----------- | ----------- | ----------- | ----------- |
| = | Boolean | Use to check whether 2 text values are equal | "includeIf": "${user.affinityGroup = 'agent'}"<br><br>substring(addressNI.postcode,0,2)&nbsp;=&nbsp;'BT' |
***

### Add to list expressions
| Expression| Details | Example |
| ----------- | ----------- | ----------- |
| count | Use to count the number of times a field appears in an Add to list. Useful to count how many items there are in an Add to list, or how many times a user answered a conditional question. | ${addAnotherItem.count}<br><br>${additionalAmount.count} |
| first | Use to determine if the item being added is the first item in Add to list, and if required have a slightly different journey. Consideration needs to be given to the fact that removing the first item in an Add to list will make the second item become the first item. | "includeIf": "${addAnotherItem.first}"<br><br>"includeIf": "${!addAnotherItem.first} |
| index n | Use this to alter content for the first n items added. Should not be used to control user journeys as removing an item in Add to list would then be confusing to the user when the index changes | "${if directorName.1 then 'Name of first director' else ''" |
| n | Use this to replay the instance in Add to list | "caption": "Director $n" |
| size | Use this to determine how many times a choice (radio or checkbox) has been selected by a user within Add to list. Uses the index of the choice or the value of the choice if the choice has been assigned a value in the form | ${typeOfVehicle.1.size}<br><br>${typeOfVehicle.CAR.size} |
| sum| Use to sum a numeric field in an Add to list | ${costOfProduct.sum} |
***

### Logic expressions
| Expression| Details | Example |
| ----------- | ----------- | ----------- |
| if {a} then {b} else {c} | Use this to have conditional content on a page | "label": "${if userIsAgent then 'Client' else applicantName} details" |
| {a} orElse {b} | Use this to have conditional content on a page based on fields. The expression will return the first field that exists in the form | "label": "${agentName orElse applicantName} details" |
| contains | Use on choice components (radio and checkbox) to determine what answers the user selected. A choice that allows multiple choices (checkboxes) will never work with = so contains determines whether the checkboxes selected contain a given answer. It is better to always use contains on choice components to avoid confusion when = is also an arithmetic expression  | "includeIf": "${rightSelect contains 3}" |
| && | Use to add **and** between 2 conditions in an expression | ${radioSelected contains 1 && user.affinityGroup = 'agent'} |
| \|\| | Use to add **or** between 2 conditions in an expression | ${radioSelected contains 1 \|\| user.affinityGroup = 'agent'} |
| ! | Use to negate an expression | ${!radioSelected contains 0}|
***

### User expressions
| Expression| Details | Example |
| ----------- | ----------- | ----------- |
| auth.ctutr | This can be used to play back the Corporation Tax UTR for a user that is enrolled for Corporation Tax in the account that they are signed into | ${auth.ctutr} |
| auth.email | This can be used to play back the email address in the account that they are signed into, or the email address they used for a form accessed using email verification | ${auth.email} |
| auth.emailLogin | Use this to determine if a user signed in using email verification | "includeIf": "${auth.emailLogin}" |
| auth.ggLogin | Use this to determine if a user signed in using Government Gateway | "includeIf": "${auth.ggLogin}" |
| auth.itmpAddress | This can be used to play back the ITMP address in the account that they are signed into. This will only work for users with a NINO in their account with a confidence level of 200 or above | ${auth.itmpAddress}<br><br>"value": "${auth.itmpAddress}" |
| auth.itmpAddress.country | This can be used to play back or check the ITMP address country in the account that they are signed into. Will be empty for UK addresses. This will only work for users with a NINO in their account with a confidence level of 200 or above| ${auth.itmpAddress.country}<br><br>"includeIf": "${auth.itmpAddress.country != ''}" |
| auth.itmpDateOfBirth | This can be used to play back the ITMP date of birth in the account that they are signed into. This will only work for users with a NINO in their account with a confidence level of 200 or above | ${auth.itmpDateOfBirth}<br><br>"validIf": "${auth.itmpDateOfBirth before TODAY - 18y}" |
| auth.itmpName | This can be used to play back the ITMP name in the account that they are signed into. This will only work for users with a NINO in their account with a confidence level of 200 or above | ${auth.itmpName} |
| auth.itmpName.givenName | This can be used to play back the given name part of the ITMP name | ${auth.itmpName.givenName} |
| auth.itmpName.middleName | This can be used to play back the middle name part of the ITMP name | ${auth.itmpName.middleName } |
| auth.itmpName.familyName | This can be used to play back the family name part of the ITMP name | ${auth.itmpName.familyName } |
| auth.payeNino | This can be used to play back the National Insurance number in the account that they are signed into. | ${auth.payeNino} |
| auth.payeref | This can be used to play back the Employer PAYE reference for a user that is enrolled for Employer PAYE in the account that they are signed into. The reference contains both the tax office and tax office reference number e.g. 123/AB456. | ${auth.payeref} |
| auth.sautr | This can be used to play back the Self Assessment UTR for a user that is enrolled for Self Assessment in the account that they are signed into | ${auth.sautr} |
| auth.vrn | This can be used to play back the VAT registration number for a user that is enrolled for MTD VAT in the account that they are signed into | ${auth.vrn} |
| param | This can be used to retrieve a parameter that was passed to the form on the URL like the following <br><br>https://<area>www.tax.service.gov.uk/submissions/new-form/form-id<strong>?amount=123.45</strong>. <br><br>We should never allow a parameter to be passed that contains PII. | ${param.amount}  |
| user.affinityGroup | This can be used to determine if the user is an individual, organisation or agent | "includeIf": "${user.affinityGroup = 'agent'}" |
| user.credentialRole | This can be used to determine if an organisation or agent user is the user (Admin) or an assistant. For individual accounts there can be no assistant | "includeIf": "${user.credentialRole = 'assistant'}" |
| user.enrolments.{service}.{identifier} | This can be user to check a service enrolment in a user's account | "agentReferenceNumber": "${user.enrolments.HMRC-AS-AGENT.AgentReferenceNumber}" |
***

## Functions
| Fucation | Details | Example |
| ----------- | ----------- | ----------- |
| bulletedList | This can be used to replay checkboxes selected from a choice component, or data from a field within add to list component as a bulleted list | ${bulletedList(choiceFieldId)}<br>${bulletedList(addToListFieldId)} |
| bulletedListChoicesSelected | This can be used to replay all choices selected by a user in radios/checkboxes across multiple items in add to list. Useful when hiding choices already selected in add to list choice component. | ${bulletedListChoicesSelected(choiceFieldId)} |
| capitalize | This can be used to capitalise the first character in a field or expression. Useful when converting names from an HMRC account from uppercase to mixed case | ${capitalize(lowercase(auth.itmpName.givenName))} |
| capitalizeAll | This can be used to capitalise the first character of all words in a field or expression. Useful when converting names from an HMRC account from uppercase to mixed case | ${capitalize(lowercase(auth.itmpName))} |
| choice | This will replay the radio that was selected by a user on radio buttons choice. It replays the choice visible to the user and not the hidden value of that chaoice | ${choice(fieldId)} |
| choicesAvailable | This can be used by the designer to check how many choices were available to the user to select | ${choicesAvailable(choiceField)} |
| lastOption | Returns the displayed label of the only remaining option in a choice field, after option conditions and previously selected choices have been taken into account. Returns an empty value if there is not exactly one remaining option. Useful in whenOnlyOneChoiceRemains information text. | ${lastOption(choiceField)} |
| choicesCount | This can be used by the designer to check how many choices were visible to the user before the user added anything in an add to list when the add to list has the property "hideChoicesSelected": true. It excludes choices hidden with an inlcudeIf expression. | ${choicesCount(choiceField)} |
| choicesSelected | This can be used by the designer to check how many choices were selected by the user when a choice is checkboxes | ${choicesSelected(choiceField)}<br>${choicesSelected(refundDutyType) > 1 } |
| concat | This can be used to concatenate text and fields together within another expression | ${if agent then concat('Is ',nameField,' your client?') else concat('Are you power of attorney for ',nameField)}|
| count | This can be used to count the number of items retrieved in an array from a dataRetrieve | ${count(dataRetrieve.individualsEmployments)} |
| day| This can be used to extract the day from a date | ${day(TODAY)}<br>${day(dateField)+1} |
| duplicateExists | This can be used to check if a duplicate exists in an add to list. Useful to use in includeIf and removeItemIf properties on a page in add to list | "includeIf":&nbsp;"${duplicateExists(nameField)}"<br>"removeItemIf":&nbsp;"${duplicateExists(nameField,dobField)}" |
| duplicateNotExists | This can be used to check if a duplicate does not exist in an add to list. Useful to use in validator validIf properties on a field in add to list | "validIf":&nbsp;"${duplicateNotExists(nameField)}"<br>"validIf":&nbsp;"${duplicateNotExists(nameField,dobField)}" |
| getCountry | Gets the country name for a country code, useful to get the country for a nationality selected in a lookup. <br><br><strong>Note -</strong>Returns nothing if there is no country for the country code, for example when the user selects 'Stateless' in the nationality lookup. | ${getCountry(nationality.column.CountryCode)} |
| getSicDescription | Gets the SIC description for a SIC code, useful to get the SIC description for display when only the SIC code has been returned from Companies House dataRetrieve | ${getSicDescription(dataRetrieve.company.sicCode1)} |
| hideZeroDecimals | This can be used to hide zero decimals in smart strings so that a number appears as 1,234 rather than 1,234.00 | ${hideZeroDecimals(amount)} |
| lowercase | This can be used to convert text into lowercase. Useful to convert text from HMRC systems (stored in uppercase) to lowercase before using the function capitalizeAll to capitalise he first letter of each part of the name. | ${lowercase(auth.itmpName)} |
| month | This can be used to extract the month from a date | ${month(TODAY)}<br>${month(dateField)} |
| noMoreChoices | This can be used when a choice within add to list has the property "hideChoicesSelected": true, and can be used to prevent the form presenting a choice with no choices | "repeatsUntil": "${noMoreChoices (choiceField)}" |
| numberedList | This can be used to replay checkboxes selected from a choice component, or data from a field within add to list component as a numbered list | ${numberedList(choiceFieldId)}<br>${numberedList(addToListFieldId)} |
| numberedListChoicesSelected | This can be used to replay all choices selected by a user in radios/checkboxes across multiple items in add to list. Useful when hiding choices already selected in add to list choice component. | ${numberedChoicesSelected(choiceFieldId)} |
| period | This function can be used to determine the number of years, months and days between 2 dates. These all work together so January 1st 2024 to February 15 2024 will return 1 year, 1 month and 14 days. The total months can be returned using totalMonths<br><br><strong>Note - </strong>When the function is used outside of add to list on dates inside add to list it will sum the difference between all the dates entered in the fields| ${period(startDate,endDate).years}<br><br>${period(startDate,endDate).months}<br><br>${period(startDate,endDate).days}<br><br>${period(startDate,endDate).totalMonths} |
| removeSpaces | This can be used to remove spaces from text. Useful to remove spaces from a NINO when other systems (e.g. DMS/robotics) need the NINO without spaces | ${removeSpaces(nino)} |
| substring | This can be used to extract text for part of string, or extract from a position to the end of the string. | ${substring(address.postcode,0,2)}<br>${substring(address.postcode,2)} |
| taxYear | This can be used to get a tax year for a date. It returns the tax year end so for 2025 to 2026 it returns 2026. | ${taxYear(TODAY)}<br>${taxYear(dateField)} |
| taskStatus | This can be used to check the status of a task. Useful to block a task from being started until an earlier task is complete. A task that has dependencies (smart strings or expressions) on an earlier task will be implicitly blocked anyway, but this allows designers to stop a task explicitly. | "startIf": "${taskStatus(taskId) = 'Completed'} |
| totalChoicesSelected | This can be used to return the number of choices a user has selected for a choice in add to list | ${totalChoicesSelected(choiceField)} |
| uppercase | This can be used to convert text into all uppercase | ${uppercase(address.postcode)} |
| weeksBetween | This can be used to determine the number of weeks between 2 dates, and when used in add to list the number of weeks can be summed | weeksBetween(startDate,endDate)<br>weeksBetween(startDate,endDate).sum |
| year | This can be used to extract the year from a date | ${year(TODAY)}<br>${year(TODAY)+1} |
| yearToDate | This can be used to convert a year into a date. Useful for setting tax year start and end dates for a given year | ${yearToDate('0504',taxYearChoice)} |

***