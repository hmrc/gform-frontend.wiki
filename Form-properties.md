## Acknowledgement page
## Authority configuration
## Declaration page
## Destination section
## Email
## Expressions and Boolean expressions
## Form definition
The following properties are required for each form.
| Property | Values | Description |
| ----------- | ----------- | ----------- |
| _id | Text | Used as the uri in the form url |
| formName | Text | Form name displayed in the gov.uk header on each page |
| description | Text | Description of the form used in the accessibility statement |
| version | Number | Version number of the form, this should be set to 1 initially and is incremented if there is a major change to the form |
| authConfig | Object | Contains information about how the user is authorised to access the form |
| sections | Array| Contains all the sections or tasks that are in a form |
| acknowledgementSection | Object | Contains details of the page that is displayed to the user when they submit the form |
| destinations | Array | Contains definitions of where a form is sent when a user submits a form |

The following properties can be added to the form
| Property | Values | Description |
| ----------- | ----------- | ----------- |
| languages| Array | This details the languages that are supported in the form. Currently english and Welsh.  |
| userResearchUrl | Text |  |
| emailTemplateId | |  |
| emailParameters | |  |
| downloadPreviousSubmissionPdf | |  |
| expressions | |  |
| expressionsOutput | |  |
| displayHMRCLogo | |  |
| showContinueOrDeletePage | |  |
| save4LaterInfoText | |  |
| booleanExpressions | |  |
| formCategory | |  |
| draftRetrievalMethod | |  |
| legacyFormIds | |  |
| dataRetrieve | |  |
| exitPages | |  |
| displayWidth | |  |



## Summary page (CYA)
## Task list