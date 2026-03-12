## What are Handlebars Payloads?
Handlebars payloads allow a form author to specify the shape of a data packet to be sent to a destination or API. The format of a handlebars payload can be either XML or JSON.

Example of a very simple XML handlebars payload:
~~~ xml
<dataStorePayload>
    <name>{{name}}</name>
    <dateStarted>{{toDesDate dateStarted}}</dateStarted>
</dataStorePayload>
~~~
The above handlebars definition will generate the following output:
~~~ xml
<dataStorePayload>
    <name>John Doe</name>
    <dateStarted>2020-07-23</dateStarted>
</dataStorePayload>
~~~
