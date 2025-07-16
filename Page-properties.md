A section or page can be added with the following JSON
~~~ json
{
  "title": "What is the name of the item?",
  "fields": [
    {
      "id": "name",
      "type": "text",
      "format": "text"
    }
  ]
}
~~~

The following properties can be used on a section or page in a form
| Property | Values | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| id | Text | n/a | |
| caption | Text or expression or mixture of both | n/a | |
| shortName | Text or expression or mixture of both | Page title is used when shortName is not defined | |
| includeIf | Expression | n/a | |
| continueIf | Boolean | true | |
| presentationHint | Text | n/a | |
| noPIITitle | Text or expression or mixture of both | n/a | |
| displayWidth | Expression | n/a | |
| continueLabel | Expression | n/a | |
| hideSaveAndComeBackButton | Expression | n/a | |
| removeItemIf | Expression | n/a | |