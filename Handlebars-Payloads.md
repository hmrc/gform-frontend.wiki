## Defining Handlebars Payloads
Handlebars payloads allow a form author to specify the shape of a data packet to be send to a destination. They can be either XML or JSON.

Example of a very simple handlebars payload:
~~~ xml
<dataStorePayload>
    <name>{{name}}</name>
    <dateStarted>{{toDesDate dateStarted}}</dateStarted>
</dataStorePayload>
~~~
The above handlebars definition will generate the following output:
~~~ xml
<dataStorePayload>
    <name>Bruce Lee</name>
    <dateStarted>2020-01-01</dateStarted>
</dataStorePayload>
~~~

