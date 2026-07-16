## Data that can be retrieved in a form from other systems
### These are the APIs that gForms can currently call via EIS
* [Retrieve Individual’s Designatory Details](https://admin.tax.service.gov.uk/integration-hub/apis/details/eacc1b91-b14c-4a94-bce7-3924a9b3b697)
* ~[API#1371 - Retrieve Employment Summary](https://admin.tax.service.gov.uk/integration-hub/apis/details/aa3543cc-7c76-4d1d-a5b2-6ee2b3f6c349)~
* [API#5115 - Employment Details and Payrolled Benefits](https://admin.tax.service.gov.uk/integration-hub/apis/details/17eeaf42-11ba-44a9-92bb-8ceaf68d260d)
* API 4 - Registration - ROSM check (ETMP)
* ~[API#1170 - Get Agent Record](https://admin.tax.service.gov.uk/integration-hub/apis/details/35ba945a-a636-4cd6-8681-967f2212a569)~
* [API#5792 - Agent Subscription](https://admin.tax.service.gov.uk/integration-hub/apis/details/ed3bdeb8-6db7-4c20-91c9-8b144aa1736b)
* [Companies House Public Data API reference](https://developer-specs.company-information.service.gov.uk/companies-house-public-data-api/reference)
* Retrieve EEITT open liability periods (EMTP)
* [API#1480 - Return Submission](https://admin.tax.service.gov.uk/integration-hub/apis/details/e1b7bebd-d2ea-4234-a4c2-6e3547b214c4)
* [API#1479 - Customer Subscription](https://admin.tax.service.gov.uk/integration-hub/apis/details/33077d7f-be6a-4b7e-94f5-bcce5f8be7c6)

### These are the APIs in the Customer Insights Platform that gForms can currently call
* [Address Verification API (address-lookup)](https://confluence.tools.tax.service.gov.uk/display/SDC/Customer+Insight+Platform+%28CIP%29+-+Attribute+Validation+APIs)
* [Bank Account Verification API (bank-account-reputation)](https://confluence.tools.tax.service.gov.uk/display/SDC/Customer+Insight+Platform+%28CIP%29+-+Attribute+Validation+APIs)
* [Bank Account Insights API (bank-account-insights)](https://confluence.tools.tax.service.gov.uk/display/SDC/Customer+Insight+Platform+%28CIP%29+-+Attribute+Validation+APIs)
* [NINO API (nino-gateway)](https://confluence.tools.tax.service.gov.uk/display/SDC/Customer+Insight+Platform+%28CIP%29+-+Attribute+Validation+APIs)

## Destinations
Destinations are systems where data can be sent to from a form when it is submitted to HMRC by the customer.

### Digital Mail Service (DMS) - Either as a pdf for operator or using robotics
Example:
~~~ json
{
  "id": "unattendedQueueDestination",
  "type": "hmrcDms",
  "failOnError": true,
  "convertSingleQuotes": true,
  "dmsFormId": "FORM123",
  "customerId": "${customerIdExp}",
  "classificationType": "TEST Queue",
  "businessArea": "TEST Bus Area"
}
~~~
#### Miscellaneous attributes
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| `formdataXml` | `true`, `false` | `false` | If this attribute is specified the zip file will always get an additional XML file added to it that contains all form data. Its name will be the submission reference without hyphens plus date and `-formdata.xml`. Eg `GW9VH37YNHPG-20260126-formdata.xml`. |
| `instructionPdfFields` | `"all"`, `"ordered"` | n/a |  If this attribute is specified then an additional PDF will be generated named submission reference without hyphens plus date and `-customerSummary.pdf` - which is the same PDF that the customer can download. The `-iform.pdf` will then contain the same as the customer summary, but with additional instruction values for case workers (these are defined throughout the form). If this attribute is not specified the `-iform.pdf` will be the same as the PDF the customer is able to download. |
| `dataOutputFormat` | `"xml"`, `"json"`, `"hbs"` | n/a | This defines the data format for the robotics file. If `hbs` is specified then a valid handlebars template named `<formId>-<destinationId>` must pre-exist within the environment. See [Handlebars Payloads](https://github.com/hmrc/gform-frontend/wiki/Handlebars-Payloads) for more information.|
| `roboticsAsAttachment` | `true`, `false` | `false` | This simply tells GForms to not add the `-robotic` suffix to the robotics filename. This way it will be treated as an attachment rather than instructions for robotics. |
| `includeAttachmentNames` | `true`, `false` | `false` | If this is specified then any attachments (file uploads) will be explicitly named within the metadata XML file. If omitted they will not be listed in the metadata. |
| `convertSingleQuotes` | `true`, `false` | `false` | We are unable to upload normal double quotes when defining some handlebars helpers within a JSON template (because they would break the JSON), so the `convertSingleQuotes` option converts them to double quotes when it loads the template into each destination at runtime. See [Handlebars Payloads](https://github.com/hmrc/gform-frontend/wiki/Handlebars-Payloads) for more information. |

#### Multiple DMS destinations
It's now possible to send different data payloads (see `"dataOutputFormat"` attribute above) to multiple DMS destinations from within the same form. In order to do this, the form author must define multiple destinations, each with a different `submissionPrefix` attribute. This prefix gets prepended to the envelope ID (so there is still only one envelope ID per form) and each zip file sent to DMS will contain metadata/robotic data associated with each destination definition.

So in conjunction with `"dataOutputFormat"` and multiple different handlebars templates created from the same underlying form dataset, the form author can send one or more payloads to different DMS queues for the same form. These are handled as a single form submission from the customer's perspective, but behind the scenes each separate SDES submission to DMS can be re-notified or re-sent individually from `eeitt-admin-frontend`.

Example:
~~~ json
{
  "id": "dmsUkManufacturers",
  "includeIf": "${refNoChoice0 contains 0}",
  "type": "hmrcDms",
  "failOnError": true,
  "convertSingleQuotes": true,
  "dmsFormId": "VAPE1",
  "customerId": "${customerIdExp}",
  "classificationType": "VD UK Manufacturers",
  "businessArea": "VAPE DUTY",
  "formdataXml": true,
  "dataOutputFormat": "hbs",
  "instructionPdfFields": "all",
  "submissionPrefix": "UK"
},
{
  "id": "dmsWarehouseKeepers",
  "includeIf": "${refNoChoice0 contains 1}",
  "type": "hmrcDms",
  "failOnError": true,
  "convertSingleQuotes": true,
  "dmsFormId": "VAPE2",
  "customerId": "${customerIdExp}",
  "classificationType": "VD Warehouse",
  "businessArea": "VAPE DUTY",
  "formdataXml": true,
  "dataOutputFormat": "hbs",
  "instructionPdfFields": "all",
  "submissionPrefix": "WK",
  "roboticsAsAttachment": true
}
~~~
### ETMP for EEITT Tax regimes
Example:
~~~ json
{
  "id": "eeittReturnApi",
  "type": "handlebarsHttpApi",
  "includeIf": "{{#if aggregatesLevyReg}}true{{else}}false{{/if}}",
  "failOnError": false,
  "profile": "des",
  "uri": "cross-regime/return/AGL/eeits/{{aggregatesLevyReg}}",
  "method": "POST"
}
~~~
### EACD - Create tax enrolment (ETMP)
Example:
~~~ json
{
  "id": "eeittRegistrationApi",
  "type": "handlebarsHttpApi",
  "includeIf": "{{and (isNull prevBusinessName) (not (exists weighbridgeChoice '1')) (not (exists weighbridgeChoice '1,'))}}",
  "failOnError": false,
  "profile": "des",
  "convertSingleQuotes": true,
  "uri": "cross-regime/subscription/AGL/utr/{{businessUtr}}",
  "method": "POST"
},
{
  "id": "taxEnrollment",
  "type": "handlebarsHttpApi",
  "includeIf": "{{isSuccessCode eeittRegistrationApi.status}}",
  "failOnError": true,
  "profile": "mdtp.tax-enrolments",
  "convertSingleQuotes": true,
  "uri": "tax-enrolments/subscriptions/{{eeittRegistrationApi.json.formBundleNumber}}/subscriber",
  "method": "PUT"
}
~~~
### Illuminate
Example:
~~~ json
{
  "id": "dataStoreIlluminate",
  "type": "hmrcIlluminate",
  "routing": "HmrcIlluminate",
  "filePrefix": "CAVR-",
  "formId": "CAVR1",
  "version": "1",
  "taxpayerId": "${customerIdExp}",
  "regime": "VD",
  "failOnError": true,
  "convertSingleQuotes": true,
  "includeSessionInfo": true,
  "formDataPayload": true,
  "handlebarPayload": false,
  "validateHandlebarPayload": false
}
~~~
### DataStore
Example:
~~~ json
{
  "id": "dataStoreStandard",
  "type": "hmrcIlluminate",
  "routing": "DataStore",
  "formId": "VAPE5",
  "version": "1",
  "taxpayerId": "${customerIdExp}",
  "regime": "VD",
  "failOnError": true,
  "convertSingleQuotes": true,
  "includeSessionInfo": true,
  "formDataPayload": true,
  "handlebarPayload": false,
  "validateHandlebarPayload": false
}
~~~
### PEGA Caseflow
This is similar to DMS destination, but the routing must be set to `PegaCaseflow`. There must also exist expressions for `caseId` and `postalCode`, as these attributes are required in the additional metadata for caseflow ingestion.

Example:
~~~ json
{
  "id": "pegaDestinationId",
  "type": "hmrcDms",
  "routing": "PegaCaseflow",
  "failOnError": true,
  "convertSingleQuotes": true,
  "dmsFormId": "PEGA123",
  "customerId": "${customerIdExp}",
  "classificationType": "TEST Queue",
  "businessArea": "TEST Bus Area",
  "caseId": "${caseflowId}",
  "postalCode": "${postalCode}"
}
~~~
