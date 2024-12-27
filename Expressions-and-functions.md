## Expressions

### Address expressions
| Expression | Details | Example |
| ----------- | ----------- | ----------- |
| = | Check the text content of the address, for example check if a postcode in Northern Ireland | substring(addressNI.postcode,0,2) = 'BT' |

***

### Overseas address expressions
| Expression | Details | Example |
| ----------- | ----------- | ----------- |
| = | Check the text content of the address, for example validate United Kingdom was not entered as country for an overseas address | address.country != 'United Kingdom' |

***

### Postcode lookup expressions
| Expression | Details | Example |
| ----------- | ----------- | ----------- |
| = | Check the text content of the address, for example check if a postcode in Northern Ireland | substring(addressNI.postcode,0,2) = 'BT' |

***

### Date expressions
| Expression| Details | Example |
| ----------- | ----------- | ----------- |
| after | | |
| before | | |
| = | | |
***

### Form expressions
| Expression| Details | Example |
| ----------- | ----------- | ----------- |
| form.id | | |
| form.lang | | |
| form.phase.is.instructionPDF | | |
| form.submissionReference | | |
| link.download | | |
| link.newSession | | |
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
| period | | ${period(startDate,endDate).years}<br/><br>${period(startDate,endDate).months}<br/><br>${period(startDate,endDate).days}<br/><br>${period(startDate,endDate).totalMonths}<br/><br>${period(startDate,endDate).sum} |
| removeSpaces | | |
| substring | | |
| year | | |
| yearToDate | | |

***