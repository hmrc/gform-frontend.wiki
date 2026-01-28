## Data that can be retrieved in a form from other systems
### These are the APIs that gForms can currently call via EIS
* [Retrieve Individual’s Designatory Details](https://admin.tax.service.gov.uk/integration-hub/apis/details/eacc1b91-b14c-4a94-bce7-3924a9b3b697)
* ~[API#1371 - Retrieve Employment Summary](https://admin.tax.service.gov.uk/integration-hub/apis/details/aa3543cc-7c76-4d1d-a5b2-6ee2b3f6c349)~
* [API#5115 - Employment Details and Payrolled Benefits](https://admin.tax.service.gov.uk/integration-hub/apis/details/17eeaf42-11ba-44a9-92bb-8ceaf68d260d)
* API 4 - Registration - ROSM check (ETMP)
* [API#1170 - Get Agent Record](https://admin.tax.service.gov.uk/integration-hub/apis/details/35ba945a-a636-4cd6-8681-967f2212a569)
* [Companies House Public Data API reference](https://developer-specs.company-information.service.gov.uk/companies-house-public-data-api/reference)
* Retrieve EEITT open liability periods (EMTP)
* [API#1480 - Return Submission](https://admin.tax.service.gov.uk/integration-hub/apis/details/e1b7bebd-d2ea-4234-a4c2-6e3547b214c4)
* [API#1479 - Customer Subscription](https://admin.tax.service.gov.uk/integration-hub/apis/details/33077d7f-be6a-4b7e-94f5-bcce5f8be7c6)

### These are the APIs in the Customer Insights Platform that gForms can currently call
* [Address Verification API (address-lookup)](https://confluence.tools.tax.service.gov.uk/display/SDC/Customer+Insight+Platform+%28CIP%29+-+Attribute+Validation+APIs)
* [Bank Account Verification API (bank-account-reputation)](https://confluence.tools.tax.service.gov.uk/display/SDC/Customer+Insight+Platform+%28CIP%29+-+Attribute+Validation+APIs)
* [Bank Account Insights API (bank-account-insights)](https://confluence.tools.tax.service.gov.uk/display/SDC/Customer+Insight+Platform+%28CIP%29+-+Attribute+Validation+APIs)
* [NINO API (nino-gateway)](https://confluence.tools.tax.service.gov.uk/display/SDC/Customer+Insight+Platform+%28CIP%29+-+Attribute+Validation+APIs)

## Systems where data can be sent to from a form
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
This is similar to DMS destination, but the routing must be set to `PegaCaseflow` and also there must exist expressions for `caseId` and `postalCode`.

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
