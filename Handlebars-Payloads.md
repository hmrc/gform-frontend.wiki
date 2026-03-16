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
