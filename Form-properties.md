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
| Property          | Values                                | Default                            | Description                                                                                               |
|-------------------|---------------------------------------|------------------------------------|-----------------------------------------------------------------------------------------------------------|
| title             | Text                                  | Will display based on formCategory | Can be defined to override the default text on the form submitted green banner                            |
| showReference     | Boolean                               | True                               | Set to False to stop the submission reference being displayed on the form submitted green banner          |
| pdf               | Object                                | n/a                                | Use this to define a header and footer to appear in the PDF that the user can download and is sent to DMS |
| htmlReceiptHeader | Text or expression or mixture of both | n/a                                | Mandatory heading when ${link.printAcknowledgementHtml} is used                                           |

### Show user answers with a HTML version that a user can save as PDF

Include `${link.printAcknowledgementHtml}` on the acknowledgement section to open the users answers in html rather than a PDF.

Full example:

~~~ json
{
  "id": "htmlAnswers",
  "type": "info",
  "label": "",
  "infoText": "[Print this page (opens in new tab)](${link.printAcknowledgementHtml})",
  "infoType": "noformat"
}
~~~

***

## Authority configuration
authConfig is used to control access to a form.

### Access form with Government Gateway
The following is the standard authConfig for a gForm and only allows access with a Government Gateway login.
~~~ json
"authConfig": {
  "authModule": "hmrc",
}
~~~

The following properties are available for the hmrc authority configuration.
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| agentAccess | Text | All agents will be allowed by default | Can be defined to control how agents access the form<br>-denyAnyAgentAffinityUser - Use this to block agent access to the form<br>-allowAnyAgentAffinityUser - use this to allow all agents access to the form.<br>-requireMTDAgentEnrolment - Use this to only allow agents with an Agent Services Account to access the form. If an agent accesses the form without one they will be redirected to set up an Agent Services Account. |
| enrolmentCheck | Text | never | checks user has an enrolment to the service with ID serviceId, potentially depending on type of user.  If they don't, they are taken to enrolmentSection (if specified). It requires serviceId to also be present.<br>- always - all users must have the given serviceId in the list of authorizedEnrolments returned by Auth.<br>- never - enrolments are not checked.<br>- forNonAgents - "Individual" and "Organisation" users must have the given serviceId in the list of authorizedEnrolments returned by Auth. "Agent" user enrolments are not checked for serviceId. |
| enrolmentSection | Text | n/a | If provided, contains a section that must be completed in the event that the user is not enroled to the service identified by serviceId. It requires serviceId to also be present. |
| legacyFcEnrolmentVerifier | Text | n/a | If enrolmentSection is provided and legacyFcEnrolmentVerifier is set, then an attempt will be made to enrol the user using the "FC" legacy pattern. |
| regimeId | Text | n/a | If provided, this is a 2 to 8 character code for the regime that this form relates to. It requires serviceId to also be present. |
| serviceId | Text | n/a | If provided, this is a service ID of the service to which the user must be enrolled. |



### Access form with Government Gateway with Identity Verification
The following authConfig can be used where an individual needs to have a certain level of IV. Where the individual doesn't have the sufficient level they are redirected to the Identity Verification journey prior to being allowed into the form.
~~~ json
"authConfig": {
  "authModule": "hmrcVerified",
  "ivFailure": "# You are unable to use this service because we have not been able to confirm your identity",
  "minimumCL": "250",
  "agentAccess": "allowAnyAgentAffinityUser",
  "allowOrganisations": false,
  "allowSAIndividuals": false
}
~~~
The following properties are required for an hmrcVerified authority configuration.
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| agentAccess | Text | All agents will be allowed by default | Can be defined to control how agents access the form<br>-denyAnyAgentAffinityUser - Use this to block agent access to the form<br>-allowAnyAgentAffinityUser - use this to allow all agents access to the form.<br>-requireMTDAgentEnrolment - Use this to only allow agents with an Agent Services Account to access the form. If an agent accesses the form without one they will be redirected to set up an Agent Services Account. |
| allowOrganisations | Boolean | Organisations not allowed by default | This can be set to true to allow organisations to access the form where a check can be made on an enrolment, for example a Corporation Tax UTR |
| allowSAIndividuals | Boolean | Individuals with Self Assessment enrolment are not allowed in by default | This can be set to true to allow individuals to access the form where they have an enrolment to Self Assessment service |
| ivFailure | Text | n/a | The message that will be displayed to a user when they fail to complete Identity Verification checks |
| minimumCL| Text | n/a | The confidence check level required for the individual's NINO. This can be set to 200 or 250. It only applies to the NINO in the individuals account and does not apply to any other users or the individuals Self Assessment UTR. |

### Access form with Email
The following is the standard authConfig for a gForm and only allows access with a verified email address.
~~~ json
"authConfig": {
  "authModule": "email",
  "emailCodeTemplate": "dynamicEmail_code"
}
~~~
The following properties are available for the email authority configuration.
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| agentAccess | Text | All agents will be allowed by default | Can be defined to control how agents access the form<br>-denyAnyAgentAffinityUser - Use this to block agent access to the form<br>-allowAnyAgentAffinityUser - use this to allow all agents access to the form.<br>-requireMTDAgentEnrolment - Use this to only allow agents with an Agent Services Account to access the form. If an agent accesses the form without one they will be redirected to set up an Agent Services Account.  |
| emailUseInfo | Text or expression or mixture of both | n/a | For email auth information on how the email address will be used by HMRC can be added here. |
| emailConfirmation | Text or expression or mixture of both | n/a | For email auth a message can be added so that the user sees an interstitial page with the title 'Email address confirmed' once they have successfully verified their email address |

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
The following can be used for testing to avoid having to sign in to a form. This form should never be used in a live form unless access to the form is restricted to users coming from another form where they have already signed in. It does not accept any other property.
~~~ json
"authConfig": {
  "authModule": "anonymous"
}
~~~
### Access form with hmrcAny
Use the HMRC Auth libraries and microservices to authenticate users. To use the hmrc auth module, gForms must be running within an HMRC MDTP environment. It does not accept any other property.
~~~ json
"authConfig": {
  "authModule": "hmrcAny"
}
~~~

***

## Declaration page
The following can be used to add a declaration section to a form. Further info fields can be added as required.
~~~ json
"declarationSection": {
  "title": "Declaration",
  "fields": [
    {
      "id": "decInfo",
      "type": "info",
      "label": "",
      "infoText": "I confirm that the information I have provided is true and complete.",
      "infoType": "noformat"
    }
  ]
}
~~~
The following properties are available on the declaration section.
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| continueLabel | Text or expression or mixture of both | Save and continue | Can be set to override the default text on the green continue button |
| includeIf | Expression | True | Can be set to an expression that will conditionally show the declaration section |

***

## Destination section
A form can define multiple destinations. Each destination can use `includeIf` to control whether it runs for a particular submission.

At least one destination that counts towards a successful submission must fire. Destinations of type `log` and `nrsOrchestrator` do not count on their own.

If every qualifying destination is skipped by its `includeIf`, the submission fails. The form is not marked Submitted and the submission confirmation email is not sent. Deferred work items created during the failed submission attempt are cleaned up.

Templates containing only `log` and/or `nrsOrchestrator` destinations are rejected when uploaded. A `stateTransition` destination can still be used for testing forms without sending data to an external system.

When using conditional routing, ensure that every valid combination of user answers enables at least one intended submission destination.

For multiple DMS destinations and their `submissionPrefix` requirements, see [Multiple DMS destinations](https://github.com/hmrc/gform-frontend/wiki/Integrations#multiple-dms-destinations).

### Status change
This destination is useful for testing forms and when the form is not being sent to DMS or Info Archive.
~~~ json
"destinations": [
  {
    "id": "transitionToSubmitted",
    "type": "stateTransition",
    "requiredState": "Submitted"
  }
]
~~~
### Submit to Digital Mail Service (DMS)
This destination is used when a form is to be sent to DMS
~~~ json
"destinations": [
  {
    "id": "dmsDestination",
    "type": "hmrcDms",
    "dmsFormId": "formId",
    "customerId": "${removeSpaces(nino)}",
    "classificationType": "QUEUE NAME PROVIDED BY OE",
    "businessArea": "QUEUE NAME PROVIDED BY OE"
  }
]
~~~

The following properties are available for the DMS destination.
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| convertSingleQuotes | Boolean | False | Set this when form is using handlebars and single quotes need to be converted to double quotes |
| dataOutputFormat| Text (xml or hbs) | n/a | Set this when an xml file is required by robotics. When set to hbs the xml output can be configured using a handlebars template |
| failOnError | Boolean | False | Set this to stop processing further destinations when the destination fails with an error |
| includeIf | Expression (including handlebars) | True | Can be set to an expression that will conditionally send the file to DMS destination |
| instructionPdfFields | Text (ordered or all) | n/a | Set this to produce a different PDF for the operations team to receive. Can be set to 'ordered' where only the section and fields defined with "instruction" property are included, or 'all' where all fields plus the section and fields defined with "instruction" property are included |

### Submit to Information Archive
This destination is used when a form is to be sent to Information Archive. This can be used when the submitted PDF is required for audit purposes and does not need to be processed by an operator like DMS. Each Information Archive destination needs configuring with the Information Archive team.
~~~ json
"destinations": [
  {
    "id": "infoArchiveVATC2C",
    "type": "hmrcInfoArchive",
    "formId": "VATC2C",
    "paymentReference": "${paymentReference}",
    "nino": "${if auth.itmpName !='' then auth.payenino else ''}",
    "utr": "${if auth.sautr != '' then auth.sautr else auth.ctutr}",
    "postalCode": "${postalCode}"
  }
]
~~~

The following properties are available for the Information Archive destination.
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| includeIf | Expression (including handlebars) | True | Can be set to an expression that will conditionally send the file to Information Archive destination |

### Submit to Data Store
This destination is used when a form is to be sent to Data Store. This can be used when HMRC Core systems need the data from the form and not just a PDF with the user's answers, and an API is not available or suitable to send the data required.
~~~ json
"destinations": [
  {
    "id": "dataStore",
    "type": "hmrcIlluminate",
    "routing": "DataStore",
    "formId": "form-template-id",
    "version": "1",
    "taxpayerId": "${nino}",
    "regime": "CT",
    "includeSessionInfo": true,
    "formDataPayload": false,
    "handlebarPayload": true,
    "validateHandlebarPayload": true
  }
]
~~~

The following properties are available for the Information Archive destination.
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| convertSingleQuotes | Boolean | False | Set this when form is using handlebars and single quotes need to be converted to double quotes |
| failOnError | Boolean | False | Set this to stop processing further destinations when the destination fails with an error |
| includeIf | Expression (including handlebars) | True | Can be set to an expression that will conditionally send the file to Data Store destination |

### Submit to API
This destination is used when a form is to be sent to an API. This can be used when HMRC Core systems need the data from the form and not just a PDF with the user's answers.
~~~ json
"destinations": [
  {
    "id": "eeittRegistrationApi",
    "type": "handlebarsHttpApi",
    "profile": "des",
    "uri": "cross-regime/subscription/APD",
    "method": "POST"
  }
]
~~~

The following properties are available for API destinations.
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| convertSingleQuotes | Boolean | False | Set this when form is using handlebars and single quotes need to be converted to double quotes |
| failOnError | Boolean | True | Set this to stop processing further destinations when the destination fails with an error |
| includeIf | Expression (including handlebars) | True | Can be set to an expression that will conditionally send the payload to the API |
| credential | Text | Not set | Selects a named credential from the selected profile's configured authorization-token-map. The name must exist in that profile. |
| http-headers | Object containing header names and expressions | Empty object | Adds request headers whose values are evaluated from form expressions. |
| validateHandlebarPayload | Boolean | False | Set to true to validate the generated JSON payload against an uploaded JSON schema. |
| jsonSchemaName | Text | Form template ID | Selects the uploaded schema to use when validateHandlebarPayload is true. |

#### Credentials and request headers

For example, the following properties can be added to an API destination:

~~~ json
"credential": "createCase",
"http-headers": {
  "x-originator": "${'gForm'}",
  "x-submission-reference": "${form.submissionReference}"
}
~~~

The selected profile must be configured by engineering, including any named credentials. Do not put authentication tokens in form templates.

Destination profiles also support `authorization-scheme`, which controls the prefix used before the configured authorization token. It defaults to `Bearer` when omitted or blank. This is a service configuration option, not a form-template property.

These capabilities support integrations such as HIP to Pega Create Case. This is separate from the Caseflow routing described on the Integrations page.

#### Asynchronous API destinations

Use `"type": "asyncHandlebarsHttpApi"` to queue an API request for background processing instead of making the request synchronously during submission.

Both `handlebarsHttpApi` and `asyncHandlebarsHttpApi` support the credential, request-header and schema-validation properties above.

Successfully queueing an asynchronous request does not mean that the downstream system has completed processing it.

For schema upload instructions and naming conventions, see [Schema validation](https://github.com/hmrc/gform-frontend/wiki/Handlebars-Payloads#schema-validation).

***

## Email

A confirmation email can be sent for each submission. These are sent by Digital Contact using one of the EEITT templates defined [here](https://www.qa.tax.service.gov.uk/hmrc-email-renderer/test-only/preview/EEITT). There is a standard email template, bespoke email templates for specific forms, or a generic email with parameters to allow customisation.

A field or expression with the id **email** needs to exist in the form template as this is where the email will be sent to.

### Standard email confirmation template
This email template will send this [standard email](https://www.qa.tax.service.gov.uk/hmrc-email-renderer/test-only/preview/html/eeitt_submission_confirmation?=) to the user when they submit, using the email address in the **email** field/expression.
~~~ json
"emailTemplateId": "eeitt_submission_confirmation"
~~~

### Configured email confirmation template
This email template will send this [configured email](https://www.qa.tax.service.gov.uk/hmrc-email-renderer/test-only/preview/html/dynamicEmail_confirmation?emailSubjectConfirmation={{emailSubjectConfirmation}}&heading1={{heading1}}&para1={{para1}}&customerName={{customerName}}&submissionReference={{submissionReference}}&para2={{para2}}&emailTeam={{emailTeam}}) to the user when they submit, using the email address in the **email** field/expression.
~~~ json
"emailTemplateId": "dynamicEmail_confirmation"
"emailParameters": [
  {
    "emailTemplateVariable": "emailSubjectConfirmation",
    "value": "${'HMRC has received your application to ...'}"
  },
  {
    "emailTemplateVariable": "heading1",
    "value": "${'HMRC has received your application to ...'}"
  },
  {
    "emailTemplateVariable": "para1",
    "value": "${'We have received your application to ...'}"
  },
  {
    "emailTemplateVariable": "submissionReference",
    "value": "${form.submissionReference}"
  },
  {
    "emailTemplateVariable": "para2",
    "value": "${'For security reasons, we have not included the details you submitted.'}"
  },
  {
    "emailTemplateVariable": "emailTeam",
    "value": "${'From HMRC'}"
  }
],
~~~

The following values are available for the **emailTemplateVariable** property in **emailParameters**.
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| heading[2..15] | Text | n/a | Up to 15 headings can be included in the email. Headings appear above the paragraph they correspond to e.g. heading4 appears above para4 |
| para[3..15] | Text | n/a | Up to 15 paragraphs can be included in the email. Paragraphs appear below the heading they correspond to e.g. para7 appears below heading7 |

## Expressions and Boolean expressions
Data is entered into a form by a user and this data can be used in expressions and smart strings within a form. For example a field **customerName** can be played back as **${customerName}** in a smart string, or a user's selected radio button on a field **userChoice** can be used in an expression to display a page like **"includeIf": "${userChoice contains 0}"**. If more complex logic is required, or a lot of reuse of the same expression is required then **expressions** and **booleanExpressions** can be defined at form level for reuse in the form.

### Expressions
Expressions can be added using the following property. The result must resolve to a number, text, date or address.
~~~ json
"expressions": {
  "email": "emailAddress orElse emailAlt orElse auth.email",
  "smartText": "if choiceField contains 1 || choiceField2 contains 1 then 'Text 1' else 'Text 2'",
  "smartText2": {
    "value": "if choiceField contains 1 || choiceField2 contains 1 then 'Text 1' else 'Text 2'",
    "type": "text"
  }
}
~~~

When an expression has been defined with a value then the following properties can be added to the expression.
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| type | Text | will default based on value of expression | Can be explicitly set to number, sterling, wholeSterling or text |
| fractionalDigits | Number | 2 | Can be specified when the type is number to change from default of 2 |
| rounding | Text | no rounding | Up - Round up (usually used when HMRC owes taxpayer)<br> Down - Round down (usually used when taxpayer owes HMRC)<br> HalfUp - Round up when more than half to next number <br>HalfDown - Round down when less than half to next number  <br><br>Can be specified when the type is number, sterling or wholeSterling. |

### Boolean expressions
Boolean expressions can be added using the following property. The result must resolve to a Boolean (i.e true or false).
~~~ json
"booleanExpressions": {
  "hasHmrcEmail": "auth.email !=''",
  "answeredNo": "choiceField contains 1 || choiceField2 contains 1"
}
~~~

***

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
| booleanExpressions | Object | Use this to define reusable Boolean expressions in the form. See [Boolean expressions](https://github.com/hmrc/gform-frontend/wiki/Form-properties/#boolean-expressions) section for details |
| dataRetrieve | Array | Can be used to retrieve data where the data being retrieved does not require user input. A good example is retrieving details about the signed in Agent where the Agent's enrolment is used. |
| phaseBanner | Text | By default all our forms are <strong>beta</strong>. This can be changed to <strong>alpha</strong>, <strong>discovery</strong> or <strong>live</strong> |
| displayHMRCLogo | Boolean | The HMRC logo is not displayed by default. Set to true to display HMRC logo |
| displayWidth | Text | This only applies to task list forms. By default the task list landing page is displayed over 2/3 width (m). It can be changed to 3/4 (l) or full width (xl) |
| downloadPreviousSubmissionPdf | Boolean | By default this is true but can be set to false to stop users being offered the opportunity to download PDF for a previous submission |
| draftRetrieval | Object | Use this to control how draft forms are saved for different user types (agent, organisation and individual). Options are 'notPermitted' and 'accessCode'. accessCode allows multiple draft forms for the user.  |
| draftRetrievalMethod | Text | By default users can save data in a form, and agents can have multiple draft forms in flight. Set this to 'notPermitted' to stop users from being able to save data. Useful for short forms or forms where a seamless journey from a service is required.  |
| emailParameters | Object | Use this to provide parameters to the email template when parameters are required. See [email](https://github.com/hmrc/gform-frontend/wiki/Form-properties/#email) section for details |
| emailTemplateId | Text | Template to use when sending confirmation email. See [email](https://github.com/hmrc/gform-frontend/wiki/Form-properties/#email) section for details |
| exitPages | Array | Use this to stop a user accessing a task list form if they do not have the correct enrolment. This is a better approach than the user have to complete a task tot be told they cannot use the account that they are signed in to.  |
| expressions | Object | Use this to define reusable expressions in the form. See [expressions](https://github.com/hmrc/gform-frontend/wiki/Form-properties/#expressions) section for details |
| expressionsOutput | Array | expressions that should be included in handlebar data for inclusion in data sent to API, Data Store or robotics destinations |
| fileSizeLimit | Number | Specify the file size limit to apply to all file uploads in the form. Useful when there are a lot of files and the default of 10MB may result in the user breaching the 150MB limit for a form |
| formCategory | Text | By default a form is a form but this be changed to a Return (hmrcReturnForm) or Claim (hmrcClaimForm) and the wording on certain pages will change accordingly (e.g the green banner on the acknowledgement page) |
| languages | Array | This details the languages that are supported in the form. Currently English and Welsh.  |
| legacyFormIds | Array | When a form is versioned the existing form can be kept in place to allow users to complete the previous version of the form |
| referrerConfig | Object | Blocks a user from accessing the form unless that accessed it from a specific URL. Useful to block users accessing a form directly when access is from a service or a user needs to read guidance first |
| save4LaterInfoText | Text | Use this to add additional content on the page that is displayed when a user clicks the 'Save and come back later' button  |
| showContinueOrDeletePage | Boolean | When a user returns to a saved form they are given the opportunity to continue the saved form, or delete and start again. This can be turned off where this question is not required such as where the form is called from another service and asking this would create a non seamless journey |
| userResearchUrl | Text | Us this to add a banner inviting users to participate in improving the service |

***

## Summary page (CYA)
The following property can be added to an add to list component to render a check your answers summary page after each item is added.
~~~ json
"summarySection": {
  "title": "Check your answers",
  "header": "Text to appear at top of summary page",
  "footer": "Text to appear at bottom of summary page"
}
~~~

The following properties are also available for the summarySection
| Property               | Values                                | Default           | Description                                                                                                              |
|------------------------|---------------------------------------|-------------------|--------------------------------------------------------------------------------------------------------------------------|
| continueLabel          | Text or expression or mixture of both | Save and continue | Alter the text that is displayed on the green continue button                                                            |
| displayWidth           | Text                                  | m                 | Use this to change the default page width (m) to 3/4 width (l) or full width (xl)                                        |
| fields                 | Array                                 | n/a               | Add info fields and table / miniSummaryList components to the summary page                                               |
| hideDefaultRows        | Boolean                               | false             | Set to true to hide kay value pairings of the form data and build a bespoke summary list using miniSummaryList component |
| pdf                    | Object                                | n/a               | Use this to add a header and/or footer to the summary pdf that the user can download                                     |
| includePrintPageButton | Boolean                               | false             | Shows "Print this page" button                                                                                           |

***

## Task list
The following can be used so that a form is displayed as a task list form with a landing page where users can complete the tasks required.
~~~ json
"sections": [
  {
    "title": "About the business",
    "tasks": [
      {
        "title": "Applicant details",
        "sections": [
          {
            "title": "What is your name?",
            "fields": [
              {
                "id": "userName",
                "type": "text",
                "format": "text"
              }
            ]
          }
        ]
      },
      {
        "title": "Business details",
        "sections": [
          {
            "title": "What is the business name?",
            "fields": [
              {
                "id": "businessName",
                "type": "text",
                "format": "text"
              }
            ]
          }
        ]
      }
    ]
  }
],
"submitSection": {
  "label": "Check and send to HMRC",
  "taskLabel": "Check answers and submit form"
},
~~~

The following properties are available for a task in a task list form
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| id | Text | n/a | Can be set to be used in functions that check the status of tasks |
| includeIf | Expression | True | Can be set to an expression that will conditionally show the task. This should only be used for static data that cannot be changed in the form (e.g. a task that is only included for an agent) |
| notRequiredIf | Expression | Derived based on data in earlier tasks | Can be set to an expression that will mark a task as not required when the expression resolves to true |
| startIf | Expression | Derived based on data used as smart strings from earlier tasks | Can be set to an expression that will stop a user starting a task until the expression resolves to true |
| summarySection | Object | n/a | A summary section (CYA) page can be added to a task to display a user's answers when the task is complete |
| declarationSection | Object | n/a | A declaration section page can be added to a task that has a summary section to allow a calculation to be displayed or for the user to confirm they agree to what they are submitting for the task completed |

***
