## What are handlebars payloads?
Handlebars payloads allow a form author to specify the shape of a data packet to be sent to a destination or API. The format of a handlebars payload can be either XML or JSON.

Example of a very simple XML handlebars payload:
~~~ xml
<customPayload>
    <name>{{name}}</name>
    <dateStarted>{{toDesDate dateStarted}}</dateStarted>
</customPayload>
~~~
The above handlebars definition will generate the following output:
~~~ xml
<customPayload>
    <name>John Doe</name>
    <dateStarted>2020-07-23</dateStarted>
</customPayload>
~~~

## How to create a handlebars payload
Handlebars payloads must be posted to the target environment before the form that uses it can be posted.

The URLs for getting and submitting handlebars payload are (these are the QA URLs, adjust accordingly for different environments):
| Verb | Description | URL |
| --- | ----------- | ------------ |
| GET | Gets all handlebars payloads available | `https://www.qa.tax.service.gov.uk/submissions/test-only/proxy-to-gform/gform/handlebarstemplates/` |
| GET | Get specific handlebars payload | `https://www.qa.tax.service.gov.uk/submissions/test-only/proxy-to-gform/gform/handlebarstemplates/<templateId>-<destinationId>` |
| POST | Submit a handlebars payload | `https://www.qa.tax.service.gov.uk/submissions/test-only/proxy-to-gform/gform/handlebarstemplates/<templateId>-<destinationId>` |

## Handlebars naming convention
Handlebars payloads are defined by a name consisting of 2 parts, as described here
~~~
<formTemplateId>-<destinationId>
~~~
So if you're defining a payload for a form with a template id of `register-business-for-net-payment-status` and it has a DMS destination with an id of `roboticDmsQueueDestination`, then the name for your handlebars template must be:
~~~
register-business-for-net-payment-status-roboticDmsQueueDestination
~~~
And the handlebars template would be stored in a file of the same name with the suffix `.hbs` in the `handlebars` folder of the GForms templates repository, as follows:
~~~
/handlebars/register-business-for-net-payment-status-roboticDmsQueueDestination.hbs
~~~
To post this handlebars payload, the body (handlebars template) would be posted to the following URL (if for QA environent):
~~~
https://www.qa.tax.service.gov.uk/submissions/test-only/proxy-to-gform/gform/handlebarstemplates/register-business-for-net-payment-status-roboticDmsQueueDestination
~~~

## Constructing a payload
There are a number of handlebars constructs that can be employed when constructing a payload. For a full list of inbuilt constructs, please see the [handlebars documentation](https://handlebarsjs.com/guide/).

All form fields are automatically available within handlebars for use in the payload. So if you have two fields defined within the GForm as `firstName` and `lastName`, then you can reference these directly from handlebars like this:
~~~ xml
<clientName>{{firstName}} {{lastName}}</clientName>
~~~
This would render (if `firstName` is John and `lastName` is Doe)...
~~~ xml
<clientName>John Doe</clientName>
~~~
If the output format required is to be JSON, the handlebars template would look something like this:
~~~ json
{
  "clientName": "{{firstName}} {{lastName}}"
}
~~~
which would produce this output:
~~~ json
{
  "clientName": "John Doe"
}
~~~

For a full data dictionary of every field available for us within a handlebars template, fill out the form in any test environment, then go to: Toolbox -> Development tools -> View handlebar json model.

This will display a JSON file containing all fields available, and will look something like this:

~~~ json
{
  "formStatus": "Summary",
  "refNoChoice0": "0",
  "summaryHtml": "htmlForPDF",
  "fileTest": "1",
  "complianceEnquiryRefNumber": "CFS-12345678",
  "itmpAddressUk": {
    "uk": "true",
    "postcode": "NW2 3CD",
    "street1": "1 Oxford Road",
    "country": "",
    "street2": "Town Centre",
    "street3": "London",
    "street4": "London England"
  },
  "dateStarted": {
    "day": "23",
    "month": "7",
    "year": "2023"
  },
  "user": {
    "enrolledIdentifier": "",
    "customerId": "AB123456C"
  },
  "name": "John Doe",
  "customerIdExp": "AB123456C",
  "submissionReference": "9KRN-F5A3-ZG6N",
  "referenceNumber": "987654321",
  "formId": "CM123456-gforms3800"
}
~~~
If we wanted to produce XML from the above for the address, we would use a handlebars template like this:
~~~ xml
<address>
  <line1>{{itmpAddressUk.street1}}</line1>
  {{#itmpAddressUk.street2}}
      <line2>{{itmpAddressUk.street2}}</line2>
  {{/itmpAddressUk.street2}}
  {{#itmpAddressUk.street3}}
      <line3>{{itmpAddressUk.street3}}</line3>
  {{/itmpAddressUk.street3}}
  {{#itmpAddressUk.street4}}
      <line4>{{itmpAddressUk.street4}}</line4>
  {{/itmpAddressUk.street4}}
  {{#itmpAddressUk.postcode}}
    <postcode>{{stripSpaces itmpAddressUk.postcode}}</postcode>
  {{/itmpAddressUk.postcode}}
</address>
~~~
In this example the `{{#itmpAddressUk.street2}}` means only put this in the output if `itmpAddressUk.street2` is defined. Notice also the helper called `stripSpaces`. This does what it says on the tin and strips spaces from the defined element.

## Handlebars helpers
There are many handlebars helpers that have been built into the GForms product. These provide further functionality specifically for GForms than what we can get out of the box. These are:
| Helper | Syntax | Value(s) | Output | Description |
|--------|--------|--------|--------|-------------|
|toEtmpDate| `{{toEtmpDate dateStarted}}` | 23/7/2023 | 20230723 | Date formatter |
|toDesDate| `{{toDesDate dateStarted}}` | 23/7/2023 | 2023-07-23 | Date formatter |
|toISO8601Date| `{{toISO8601Date dateStarted}}` | 23/7/2023 | 2023-07-23 | Date formatter |
|toISO8601DateTime| `{{toISO8601DateTime dateStarted}}` | 23/7/2023 | 2023-07-23T00:00:00 | Date formatter |
|either| `{{either maybeValue1 maybeValue2 0}}` | -, 200 | 200 | Takes from 2 to 20 values and will select the first one that is defined. In this example if maybeValue1 and maybeValue2 are not defined, it effectively falls back to 0. |

