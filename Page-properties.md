A section or page can be added with the following JSON
~~~ json
{
  "title": "What is the name of the item?",
  "fields": [
    {
      "id": "name",
      "type": "text",
      "format": "text"
    }
  ]
}
~~~
The following properties are required for a section or page title
| Property | Values                                | Default | Description                                                                                |
|----------|---------------------------------------|---------|--------------------------------------------------------------------------------------------|
| title    | Text or expression or mixture of both | n/a     | H1 to be displayed on the section or page, title to be displayed for browser window or tab |
| fields   | Array                                 | n/a     | The fields that are to be displayed on the section or page                                 |

The following properties can also be used on a section or page in a form
| Property                  | Values                                | Default                                                     | Description                                                                                                                                                               |
|---------------------------|---------------------------------------|-------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| id                        | Text                                  | n/a                                                         | An id can be added to the section or page when a link back is required from another section or page                                                                       |
| caption                   | Text or expression or mixture of both | n/a                                                         | Use this to add a caption above the section or page label                                                                                                                 |
| shortName                 | Text or expression or mixture of both | Section or page title is used when shortName is not defined | Use this to add alternate headings on the summary / CYA pages                                                                                                             |
| includeIf                 | Expression                            | True                                                        | Can be set to an expression that will conditionally show the section or page                                                                                              |
| continueIf                | Expression or Boolean                 | true                                                        | Can be set to false or an expression to stop the user being able to continue beyond this section or page. This is achieved by the green continue button not being present |
| presentationHint          | Text                                  | n/a                                                         | This can be set to 'invisiblePageTitles' to hide section and page headings in the summary / CYA pages                                                                     |
| noPIITitle                | Text or expression or mixture of both | n/a                                                         | This must be added when the section or page label contains PII and using an alternate title without PII is required                                                       |
| displayWidth              | Text                                  | m                                                           | This can be used to change the default section or page width of 2/3 (m) to 3/4 (l) or full page (xl)                                                                      |
| continueLabel             | Expression or Text                    | Save and continue                                           | Use this to change the default text on the green continue button                                                                                                          |
| hideSaveAndComeBackButton | Boolean                               | false                                                       | Set this to true to hide the grey save and come back button                                                                                                               |
| removeItemIf              | Expression                            | n/a                                                         | This can be used on pages (in add to list) only. If the expression evaluates to true when the user clicks continue then the add to list item will be removed.             |
| validators                | Array of objects                      | n/a                                                         | See Page level validators below                                                                                                                                           |

### Page level validators

Page level validators can be added to a section/page with the following JSON
~~~ json
{
  "title": "Check reference",
  "fields": [
    {
      "id": "first",
      "type": "text",
      "label": "Reference",
      "format": "text"
    },
    {
      "id": "second",
      "type": "text",
      "label": "Confirm reference",
      "format": "text"
    }
  ],
  "validators": [
    {
      "validIf": "${first = second}",
      "fieldIds": [
        "first",
        "second"
      ],
      "ariaLabel": {
        "en": "First and second details"
      },
      "errorMessage": "first and second must match"
    }
  ]
}
~~~
The following properties are required for a page level validator
| Property       | Values                                | Default | Description                                                  |
|----------------|---------------------------------------|---------|--------------------------------------------------------------|
| `validIf`      | Expression                            | n/a     | An expression that will conditionally show the error         |
| `fieldIds`     | Array                                 | n/a     | The Ids of the fields to highlight when the validation fails |
| `ariaLabel`    | Text or expression or mixture of both | n/a     | Arial label for accessibility                                |
| `errorMessage` | Text or expression or mixture of both | n/a     | The message to be displayed on the section or page           |

### Validator Rules
* Each page validator must reference at least two field ids which are adjacent input fields on the same page.
* A field id can only belong to one page validator.
* Field/Component errors take precedence across the page which means page validators are only evaluated once all component checks pass.
