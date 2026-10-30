# What are handlebars payloads?
Handlebars payloads allow a form author to specify the shape of a data packet to be sent to a destination or API. It's effectively a transformation tool from our default GForms data shape to whatever shape any given endpoint requires. The output format of a handlebars payload in GForms can be either XML or JSON.

For full documentation of the core handlebars product please visit the [handlebars website](https://handlebarsjs.com/guide/).

This page describes basic usage of handlebars, how to create a template and the GForms extensions to the standard handlebars library.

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

# How to create a handlebars payload
Handlebars payloads must be posted to the target environment before the form that uses it can be posted.

The URLs for getting and submitting handlebars payloads are (these are the QA URLs, adjust accordingly for different environments):
| Verb | Description | URL |
| --- | ----------- | ------------ |
| GET | Gets all handlebars payloads available | `https://www.qa.tax.service.gov.uk/submissions/test-only/proxy-to-gform/gform/handlebarstemplates/` |
| GET | Get specific handlebars payload | `https://www.qa.tax.service.gov.uk/submissions/test-only/proxy-to-gform/gform/handlebarstemplates/<formTemplateId>-<destinationId>` |
| POST | Submit a handlebars payload | `https://www.qa.tax.service.gov.uk/submissions/test-only/proxy-to-gform/gform/handlebarstemplates/<formTemplateId>-<destinationId>` |

# Handlebars naming convention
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

See all existing handlebars templates [here](https://github.com/hmrc/gform-templates/tree/main/handlebars).

# Data dictionary
The data dictionary defines what data is available to be used in the handlebars template.

All form fields are automatically available within handlebars templates by default. So if you have two fields defined within the GForm as `firstName` and `lastName`, then you can reference these directly from handlebars like this:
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

For a full data dictionary of every field available to us within a handlebars template, fill out the form in any test environment, then go to: Toolbox -> Development tools -> View handlebar json model.

This will display a JSON file containing all available fields, and will look something like this:

~~~ json
{
  "formStatus": "Summary",
  "refNoChoice": "0",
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
If we wanted to produce XML from the above for the address, we could use a handlebars template like this:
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
In this example the `#` sign in front of `{{#itmpAddressUk.street2}}` means only put this in the output if `itmpAddressUk.street2` is defined. Notice also the helper called `stripSpaces`. This does what it says on the tin and strips spaces from the defined element (see [handlebars helpers](#handlebars-helpers) below for more details). The above handlebars template will produce:
~~~ xml
<address>
  <line1>1 Oxford Road</line1>
  <line2>Town Centre</line2>
  <line3>London</line3>
  <line4>London England</line4>
  <postcode>NW23CD</postcode>
</address>
~~~

If you have some expressions within the GForm that you would also like to reference from the handlebars template, then you must declare these in the `expressionsOutput` array on the GForm definition. The following example will make the expressions `customerIdExp` & `postalCode` available to be used from handlebars templates. In this example `caseflowId` will not be available for use.
~~~ json
  "expressions": {
    "customerIdExp": "if auth.sautr != '' then auth.sautr else if auth.payenino != '' then auth.payenino else name",
    "postalCode": "itmpAddressUk.postcode orElse dataRetrieve.agencyInfo.postal_code",
    "caseflowId": "complianceEnquiryRefNumber"
  },
  "expressionsOutput": [
    "customerIdExp",
    "postalCode"
  ]
~~~

# How to test a handlebars template
Let's assume we're writing a handlebars template to be sent to a new destination type. The easiest way to iterate through the build/test cycle is to start with a very simple template. Post that in to the environment you're working in.

Then fill out the form and take a copy of the handlebars json model as your reference point (as described in the [data dictionary section](#data-dictionary) above).

Now on the Development Tools page of the Toolbox, you should see a list titled "Destinations with handlebar payload".

If you click on the name of the destination it will attempt to transform your handlebars template and show you the output. You can now stay on this page, make changes to the handlebars template, post them, then refresh that page. Rinse and repeat as necessary.

# Common handlebars constructs
There are a number of handlebars constructs that can be employed when constructing a payload. For a full list of inbuilt constructs, please see the [handlebars documentation](https://handlebarsjs.com/guide/builtin-helpers.html).

Here is a quick overview of the most commonly used built in constructs:

### if else
This provides a simple if then else control flow structure to decide whether to render some content.

Example:
~~~ json
{{#if agentContactName}}
  "contactName": "{{agentContactName}}",
{{else}}
  "contactName": "{{fullNameFilling}}",
{{/if}}
~~~
This example will print out `agentContactName` if it is defined, otherwise `fullNameFilling`.

### each
Each provides a way to iterate over an array of elements. So for example if we have an `addToList` called `addAnotherTobacco`, we could iterate over this like:
~~~ json
"tobaccos": [
  {{#each addAnotherTobacco}}
    {
      "typeOfTobacco": "{{match ^('0') => 'Cigarettes'; ('1') => 'Cigars'; ('2') => 'Hand-rolling tobacco'; ('3') => 'Other smoking tobacco'; ('4') => 'Chewing tobacco'; ('5') => 'Tobacco for heating'^ (stripCommas typeOfTobacco)}}",
      "additionalTobaccoDuty": "{{additionalTobaccoDuty}}",
    },
  {{/each}}      
]
~~~
_**Note**: see [match section](#match) below for more information on the `match`._

And this would produce something similar to this:
~~~ json
"tobaccos": [
  {
    "typeOfTobacco": "Cigars",
    "additionalTobaccoDuty": "1300"
  },
  {
    "typeOfTobacco": "Other smoking tobacco",
    "additionalTobaccoDuty": "5490"
  },
  {
    "typeOfTobacco": "Tobacco for heating",
    "additionalTobaccoDuty": "3278"
  }
]
~~~

# Handlebars helpers
There are many handlebars helpers that have been built into the GForms product. These provide further functionality specifically for GForms than what we can get out of the box. This table outlines the simple helpers. The more complicated helpers each have their own section below.
| Helper | Syntax | Value(s) | Output |
|--------|--------|--------|--------|
|and| `{{and expr1 expr2 expr3}}` | true, true, true | "true" |
| |  | true, true, false | "false" |
| base64Encode | `{{base64Encode name}}` | John Doe | Sm9obiBEb2U= |
|booleanToYesNo|`{{booleanToYesNo (greaterThan fileTest 5)}}` | 3 | No |
| | | 7 | Yes |
|capitaliseFirst|`{{capitaliseFirst name}}`| john | John |
|currentDate | `{{currentDate}}` | - | 20260316 |
|currentMonth | `{{currentMonth}}` | - | 3 |
|currentTimestamp | `{{currentTimestamp}}` | - | 2026-03-16T15:14:58.850Z |
|desCurrentDate| `{{desCurrentDate}}` | - | 2026-03-16 |
|either| `{{either maybeValue1 maybeValue2 0}}` (up to 20 values) | -, 200, 0 | 200 |
| | | -, -, 0 | 0 |
| | | 300, 100, 0 | 300 |
| elementAt | | | see [elementAt section](#elementat) below |
|equal | `{{equal fileCount 5}}` | 3 | "false" |
| |  | 5 | "true" |
|greaterThan | `{{greaterThan fileCount 5}}` | 3 | "false" |
| |  | 7 | "true" |
|isNotNull | `{{isNotNull referenceNumber}}` | 1234 | "true" |
| | | - | "false" |
|isNull | `{{isNull referenceNumber}}` | 1234 | "false" |
| | | - | "true" |
|lessThan | `{{lessThan fileCount 5}}` | 3 | "true" |
| |  | 7 | "false" |
|match |  | | see [match section](#match) below |
|not| `{{not (equal fileCount 5)}}` | 3 | "true" |
| |  | 5 | "false" |
|or| `{{or expr1 expr2 expr3}}` | false, true, false | "true" |
| |  | false, false, false | "false" |
| plus | `{{plus 1 @index}}` | 5 | 6 |
| removeEmptyAndGet | | | see [removeEmptyAndGet section](#removeemptyandget) below |
| strEqual | `{{strEqual VATConfirm 'yes'}}` | "no", "yes" | false |
| | | "yes", "yes" | true |
| stripCommas | `{{stripCommas valueWithCommas}}` | uk, us, fr | uk us fr |
| stripSpaces | `{{stripSpaces postcode}}` | NW2 3CD | NW23CD |
| toBoolean | | | see [toBoolean section](#toboolean) below |
|toDesAddressWithoutPostcode|`{{toDesAddressWithoutPostcode itmpAddressUk}}` | see above | "addressLine1":"1 Oxford Road","addressLine2":"Town Centre","addressLine3":"London","addressLine4":"London England" |
|toDesDate| `{{toDesDate dateStarted}}` | 23/7/2023 | 2023-07-23 |
|toEtmpDate| `{{toEtmpDate dateStarted}}` | 23/7/2023 | 20230723 |
|toEtmpParamSequence | `{{toEtmpParamSequence @index}}` | 0 | 01 |
| | | 5 | 06 |
| | | 23 | 24 |
|toEtmpTelephoneNumber | `{{toEtmpTelephoneNumber userPhone}}` | +44 121 737 3737 | 0044 121 737 3737 |
|toRcmAddressWithoutPostcode |`{{toRcmAddressWithoutPostcode itmpAddressUk}}` | see above | "AddressLine1":"1 Oxford Road","AddressLine2":"Town Centre","AddressLine3":"London","AddressLine4":"London England" |
|toISO8601Date| `{{toISO8601Date dateStarted}}` | 23/7/2023 | 2023-07-23 |
|toISO8601DateTime| `{{toISO8601DateTime dateStarted}}` | 23/7/2023 | 2023-07-23T00:00:00 |
|truncate (block helper)| | | see [truncate section](#truncate) below |
|yesNoNull|`{{yesNoNull refNoChoice}}` Yes/No choices| 0 | Yes |
| | | 1 | No |
| | | - | null |

## match
The `match` helper allows us to perform a lookup based on a value. This is most useful when we have a choice component within a form and we need to convert the value (or values) that have been selected into human meaningful values.

Let take this choice component as an example:
~~~ json
{
  "type": "choice",
  "id": "typeOfTobacco",
  "label": "Select one type. You will be able to select more later.",
  "shortName": "Type of tobacco",
  "choices": [
    "Cigarettes, tax code 611",
    "Cigars, tax code 615",
    "Hand-rolling tobacco, tax code 619",
    "Other smoking tobacco, tax code 623",
    "Chewing tobacco, tax code 627",
    "Tobacco for heating, tax code 633"
  ]
}
~~~
In our output data we will get a value like this:
~~~ json
"typeOfTobacco": "4"
~~~
So if we simply used handlebars to get the type, like this
~~~ json
"type": "{{typeOfTobacco}}"
~~~
it would produce
~~~ json
"type": "4"
~~~
In order to produce a meaningful value we can use the `match` helper to create a lookup. It looks like this:
~~~ json
"type": "{{match ^('0') => 'Cigarettes'; ('1') => 'Cigars'; ('2') => 'Hand-rolling tobacco'; ('3') => 'Other smoking tobacco'; ('4') => 'Chewing tobacco'; ('5') => 'Tobacco for heating'^ (stripCommas typeOfTobacco)}}"
~~~
which will now produce
~~~ json
"type": "Chewing tobacco"
~~~

_**IMPORTANT:** If using a helper like this you **MUST** declare convert single quotes as true on the destination, otherwise the handlebars processor will fail when it tries to process the template._
~~~ json
"convertSingleQuotes": true
~~~
We are unable to upload normal double quotes when defining these helpers within a JSON file (because they would break the JSON), so the `convertSingleQuotes` option converts them to double quotes when it loads the template into each destination at runtime.

## removeEmptyAndGet
Remove empty and get takes a minimum of 3 arguments, the default value, a zero-based index and then 1 or more values/expressions.
~~~ json
"removeEmptyAndGet": "{{removeEmptyAndGet default index expr1 expr2 expr3 ...}}"
~~~
This helper first removes any values from the expressions that are empty, then it will get the nth element (defined by index, which is zero-based) from the remaining non-empty values _**if it can**_. ie. if the remaining list has enough items to get the nth one from it. If it cannot get the nth item it returns the default value.

Examples:
| Expression | Result |
|------------|--------|
|`{{removeEmptyAndGet 'Default' 1 'Zero' 'One' 'Two'}}` | One |
|`{{removeEmptyAndGet 'Default' 1 'Zero' '' 'Two'}}` | Two |
|`{{removeEmptyAndGet 'Default' 2 'Zero' '' 'Two'}}` | Default |

## truncate
This is a block helper that will truncate any text, or resulting text from further handlebars expressions to the specified number of characters. It takes 1 parameter.

Because it is a block helper it must have both opening and closing handlebars tags:
~~~
{{#truncate 1000}} ...any other content... {{/truncate}}
~~~

Simple examples:
| Expression | Result |
|------------|--------|
|`{{#truncate 6}}1234567890{{/truncate}}` | 123456 |
|`{{#truncate 100}}1234567890{{/truncate}}` | 1234567890 |
|`"{{#truncate 14}}{{#each listOfItems}}{{listItem}},{{/each}}{{/truncate}}"` | "item1,item2,it" |

## elementAt
The `elementAt` helper gets an element from an array of values.
~~~ json
"name": "{{elementAt arrayName @index}}"
~~~
If we have the following data available:
~~~ json
"premises": [
  "Trading name 1",
  "Trading 2",
  "Third Premises"
]
~~~
The following results can be obtained:
|Expression|Result|
|----------|------|
|`{{elementAt premises 0}}`|Trading name 1|
|`{{elementAt premises 2}}`|Third Premises|

## toBoolean
We have a number of what look like boolean operators within our handlebars helpers. However, these only return a string representing a boolean. Therefore we can not use the result of these in an actual boolean expression, such as an `if`.

For example, the following handlebars template will ALWAYS be true and result in "There are more than 5 files", because "false" is truthy, and "true" is also truthy (truthy means it has a value other than 0, empty string or null)...
~~~ json
{{#if (greaterThan fileCount 5)}}
  "There are more than 5 files"
{{else}}
  "There are not enough files"
{{/if}}
~~~

So the only way to get the above expression to work correctly is to convert the string outputs to actual booleans.
~~~ json
{{#if (toBoolean (greaterThan fileCount 5))}}
  "There are more than 5 files"
{{else}}
  "There are not enough files"
{{/if}}
~~~

# Schema validation
JSON Handlebars payloads can be validated against a JSON schema uploaded to the same environment. A form can use different schemas for different destinations, or share a schema between destinations.

Schema validation is supported for `handlebarsHttpApi`, `asyncHandlebarsHttpApi` and `hmrcIlluminate` destinations. Only JSON payloads can be validated. This feature does not add schema validation to `hmrcDms` destinations.

The URLs for getting and submitting schemas are shown below. These are QA URLs; adjust them for other environments.

| Verb | Description | URL |
| --- | ----------- | ------------ |
| GET | Get all schemas | `https://www.qa.tax.service.gov.uk/submissions/test-only/proxy-to-gform/gform/handlebars-schemas/` |
| GET | Get a specific schema | `https://www.qa.tax.service.gov.uk/submissions/test-only/proxy-to-gform/gform/handlebars-schemas/<schemaName>` |
| POST | Submit a schema | `https://www.qa.tax.service.gov.uk/submissions/test-only/proxy-to-gform/gform/handlebars-schemas/<schemaName>` |

All Handlebars JSON schemas are stored in the `jsonSchemas` directory of the `gform-templates` repo. See all existing JSON schemas [here](https://github.com/hmrc/gform-templates/tree/main/jsonSchemas).

## Using the default schema

Set `validateHandlebarPayload` to `true` on the destination to enable validation. You do not need to specify `jsonSchemaName`: if omitted, empty or whitespace-only, it defaults to the form template ID.

For example, if the form template ID is `register-business`, this configuration uses the schema uploaded as `register-business`:

~~~ json
"validateHandlebarPayload": true
~~~

An empty schema name uses the same default:

~~~ json
"validateHandlebarPayload": true,
"jsonSchemaName": ""
~~~

## Selecting a different schema

To use a schema with a different name, set `jsonSchemaName` on the destination:

~~~ json
"validateHandlebarPayload": true,
"jsonSchemaName": "registration-api-schema"
~~~

This configuration uses the schema uploaded as `registration-api-schema`. Each destination can use the default schema or select a different one.

The selected schema must already exist in the environment before the form template is uploaded. Defaulting the schema name does not create a schema automatically.

Validation requires a non-empty Handlebars payload. API destinations must use `payloadType: "json"`, which is their default payload type. An `hmrcIlluminate` destination must also set `handlebarPayload: true`.

The Handlebars payload naming convention remains `<formTemplateId>-<destinationId>`. The `jsonSchemaName` property selects the schema, not the Handlebars template.

## Example schema

Here is an example of one of the simplest schemas you can post:
~~~ json
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "title": "gforms3927 json schema",
  "description": "version 1",
  "type": "object",
  "properties": {
    "data": {
      "type": "object",
      "additionalProperties": true
    }
  },
  "required": [
    "metaData",
    "userSession",
    "data"
  ]
}
~~~

This schema will be used for validating the handlebars output every time it's generated. So it will also work while testing the handlebars template using the Toolbox. This is a good method to ensure your handlebars template output meets the target data shape.