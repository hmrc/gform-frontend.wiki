## Expressions

### Address expressions
| Expression | Details | Example |
| ----------- | ----------- | ----------- |
| substring | Check the content of a postcode, for example check if a postcode in Northern Ireland | substring(addressNI.postcode,0,2) = 'BT' |

***

### Overseas address expressions
| Expression | Details | Example |
| ----------- | ----------- | ----------- |
| .country | Check the country that was selected, for example validate United Kingdom was not entered as country for an overseas address | address.country != 'United Kingdom' |

***

### Postcode lookup expressions
| Expression | Details | Example |
| ----------- | ----------- | ----------- |
| substring | Check the content of a postcode, for example check if a postcode in Northern Ireland | substring(addressNI.postcode,0,2) = 'BT' |

***

### Numerical expressions

***

### Text expressions

***

### Date expressions

***

### Add to list expressions
| Expression| Details | Example |
| ----------- | ----------- | ----------- |
| count | | |
| n | | $n or .1 |
| size | | |
| sum| | |
***

### Task list expressions

***

### Logic expressions

***

## Functions
| Fucation | Details | Example |
| ----------- | ----------- | ----------- |
| capitalize | | |
| capitalizeAll | | |
| choice | | |
| choicesSelected | | |
| concat | | |
| count | | |
| day| | |
| duplicateExists | | |
| duplicateNotExists | | |
| getCountry | Gets the country name for a country code, useful to get the country for a nationality selected in a lookup. Returns nothing if there is no country for the country code, for example when the user selects 'Stateless' in the nationality lookup. | ${getCountry(nationality.column.CountryCode)} |
| getSicDescription | Gets the SIC description for a SIC code, useful to get the SIC description for display when only the SIC code has been returned from Companies House dataRetrieve | ${getSicDescription(dataRetrieve.company.sicCode1)} |
| hideZeroDecimals | | |
| lowercase | | |
| month | | |
| period | | days, months, years, totalMonths, sum |
| removeSpaces | | |
| substring | | |
| year | | |
| yearToDate | | |

***