## Acknowledgement page
The following can be used as the acknowledgement section for a form. Further info fields can be added as required.
~~~ json
  "acknowledgementSection": {
    "fields": [
      {
        "id": "nextSteps",
        "type": "info",
        "label": "",
        "infoText": "We have sent you a confirmation email.\n\n[Print or save a PDF copy of your form](${link.printAcknowledgementPdf})",
        "infoType": "noformat"
      }
    ]
  }
~~~
The following properties are available on the acknowledgement section
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| title | Text | Will display based on formCateogry | Can be defined to override the default text on the form submitted green banner |
| showReference | Boolean | True | Set to False to stop the submission reference being displayed on the form submitted green banner  |
| pdf | Object | n/a | Use this to define a header and footer to appear in the PDF that the user can download and is sent to DMS |

## Authority configuration
authConfig is used to control access to a form.
### Access form with Government Gateway
The following is the standard authConfig for a gForm and only allows access with a Government Gateway login.
~~~ json
  "authConfig": {
    "authModule": "hmrc",
  }
~~~
### Access form with Government Gateway with Identity Verification
The following authConfig can be used where an individual needs to have a certain level of IV. Where the individual doesn't have the sufficient level they are redirected to the Identity Verification journey prior to being allowed into the form.
~~~ json
  "authConfig": {
    "authModule": "hmrcVerified",
    "ivFailure": "# You are unable to use this service because we have not been able to confirm your identity",
    "minimumCL": "250",
    "allowOrganisations": false,
    "allowSAIndividuals": false
  },
~~~
The following properties are available on the authority configuration section for hmrcVerified.
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| allowOrganisations | Boolean | Organisations not allowed by default | This can be set to true to allow organisations to access the form where a check can be made on an enrolment, for example a Corporation Tax UTR |
| allowSAIndividuals | Boolean | Individuals with Self Assessment enrolment are not allowed in by default | This can be set to true to allow individuals to access the form where they have an enrolment to Self Assessment service |

### Access form with Government Gateway or email
The following authConfig can be used where we want to allow users also be allowed to access the form with a verified email address. This should only be used if there is a strong reason that the users may not be able to sign up for a Government Gateway account. For example, where users are individuals based overseas and may not have a national insurance number or other documents required to set up a Government Gateway account. Government Gateway should always be an option to sign in as there will always be users that can access a form in this way.
~~~ json
  "authConfig": {
    "authModule": "composite",
    "configs": [
      {
        "authModule": "hmrc"
      },
      {
        "authModule": "email",
        "emailCodeTemplate": "dynamicEmail_code"
      }
    ]
  }
~~~

### Access form with no sign in required
The following can be used for testing to avoid having to sign in to a form. This form should never be used in a live form unless access to the form is restricted to users coming from another form where they have already signed in.
~~~ json
  "authConfig": {
    "authModule": "anonymous"
  }
~~~
### Properties that can be used in authConfig
The following properties are available on the authority configuration section.
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| agentAccess | Text | All agents will be allowed by default | Can be defined to control how agents access the form<br>- denyAnyAgentAffinityUser will block all agents<br>- requireMTDAgentEnrolment will allow agents with an Agent Services Account and redirect agents without one to set up an Agent Services Account |
| emailUseInfo | Text or expression or mixture of both | n/a | For email auth information on how the email address will be used by HMRC can be added here. |
| emailConfirmation | Text or expression or mixture of both | n/a | For email auth a message can be added so that the user sees an interstitial page with the title 'Email address confirmed' once they have successfully verified their email address |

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
| developmentPhase | Text |  |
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