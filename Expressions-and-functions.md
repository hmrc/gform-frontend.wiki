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
| after | Boolean | Used to check if a date is after another date, or a fixed date. The +/- d, m and y delta can be applied to the expression | ${endDate&nbsp;after&nbsp;startDate}<br/><br>${endDate&nbsp;after&nbsp;startDate&nbsp;+1y} |
| before | Boolean | Used to check if a date is before another date, or a fixed date. The +/- d, m and y delta can be applied to the expression | ${startDate&nbsp;before&nbsp;'31122024'}<br/><br>${startDate&nbsp;before&nbsp;endDate&nbsp;-1m} |


***

### Form expressions
| Expression| Details | Example |
| ----------- | ----------- | ----------- |
| form.id | This is a legacy expression and should not be used in forms. It can be used as part of a url to generate a link | /submissions/sign-out/${form.id}. The expression ${link.signOut} should be used in new forms |
| form.lang | Returns the language the user is completing the form in and could be used to ask specific questions to Welsh users | "includeIf": "${form.lang = 'CY'}" |
| form.phase.is.instructionPDF | This is a special expression used on sections/pages to have a hidden page (from user completing form) that will be used to generate a bespoke section in an instruction pdf that will only be seen by operators | "includeIf": "${form.phase.is.instructionPDF}" |
| form.submissionReference | Allows for replaying of the submission reference to the user in places other than the green banner on the acknowledgement page | Payment reference - ${form.submissionReference} |
| link.download | Allows for a link to download a template that is being hosted by gForms. The template must be added by engineering team for this to work | [download an Excel (XLSX) spreadsheet template](${link.download.CIS304-partnership-template.xlsx}) |
| link.newSession | Allows for a link to be created for a user to be taken to the start of a form and sign in again. Useful where a user may be signed into the incorrect account. | "redirectUrl": "${link.newSession}" |
| link.{pageId} | | |
| link.printAcknowledgementPdf | | |
| link.printSummaryPdf | | |
| link.signOut | | |
| link.'{url}' | | |
***

### Numerical expressions
| Operator | Returns |Details | Example |
| ----------- | ----------- | ----------- | ----------- |
| + | Number | | |
| - | Number | | |
| * | Number | | |
| / | Number | | |
| = | Boolean | | |
| != | Boolean | | |
| > | Boolean | | |
| < | Boolean | | |
| >= | Boolean | | |
| <= | Boolean | | |

***

### Text expressions
| Expression| Details | Example |
| ----------- | ----------- | ----------- |
| = | | |
***

### Add to list expressions
| Expression| Details | Example |
| ----------- | ----------- | ----------- |
| count | | |
| first | | |
| n | | $n or .1 |
| size | | |
| sum| | |
***

### Task list expressions

***

### Logic expressions
| Expression| Details | Example |
| ----------- | ----------- | ----------- |
| if {a} then {b} else {c} | | |
| {a} orElse {b} | | |
| contains | | |
| && | | |
| \|\| | | |
| ! | | |
***

### User expressions
| Expression| Details | Example |
| ----------- | ----------- | ----------- |
| auth.ctutr | | |
| auth.email | | |
| auth.emailLogin | | |
| auth.ggLogin | | |
| auth.itmpAddress | | |
| auth.itmpAddress.country | | |
| auth.itmpDateOfBirth | | |
| auth.itmpName | | |
| auth.itmpName.givenName | | |
| auth.itmpName.middleName | | |
| auth.itmpName.familyName | | |
| auth.payeNino | | |
| auth.payeref | | |
| auth.sautr | | |
| auth.vrn | | |
| param | |  |
| user.affinityGroup | | |
| user.credentialRole | | |
| user.enrolments.{service}.{identifier} | | |
***

## Functions
| Fucation | Details | Example |
| ----------- | ----------- | ----------- |
| bulletedList | | |
| capitalize | | |
| capitalizeAll | | |
| choice | | |
| choicesSelected | | |
| concat | | |
| count | | |
| day| | |
| duplicateExists | | |
| duplicateNotExists | | |
| getCountry | Gets the country name for a country code, useful to get the country for a nationality selected in a lookup. <br/><br><strong>Note -</strong>Returns nothing if there is no country for the country code, for example when the user selects 'Stateless' in the nationality lookup. | ${getCountry(nationality.column.CountryCode)} |
| getSicDescription | Gets the SIC description for a SIC code, useful to get the SIC description for display when only the SIC code has been returned from Companies House dataRetrieve | ${getSicDescription(dataRetrieve.company.sicCode1)} |
| hideZeroDecimals | | |
| list | | |
| lowercase | | |
| month | | |
| orderedList | | |
| period | This function can be used to determine the number of years, months and days between 2 dates. These all work together so January 1st 2024 to February 15 2024 will return 1 year, 1 month and 14 days. The total months can be returned using totalMonths<br/><br><strong>NOTE - </strong>When the function is used outside of add to list on dates inside add to list it will sum the difference between all the dates entered in the fields| ${period(startDate,endDate).years}<br/><br>${period(startDate,endDate).months}<br/><br>${period(startDate,endDate).days}<br/><br>${period(startDate,endDate).totalMonths} |
| removeSpaces | | |
| substring | | |
| taskStatus | | |
| year | | |
| yearToDate | | |

***