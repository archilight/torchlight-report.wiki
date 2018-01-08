This guide is intended to help developers create new Torchlight-Report templates.  Torchlight-Report is a templating engine that will take a Archimate model in Archi, a template and generate an output document containing filling out the template with information from the model.   The purpose of the template is enable generate of different perspectives from an archimate model.

![torchlight-model](https://raw.githubusercontent.com/archilight/torchlight-report/master/Images/torchlight-model.jpg)

The template language uses the Apache [FreeMarker](https://freemarker.apache.org/) template engine.  Fields to be replaced are created using the markup language syntax.

The template is created in Microsoft Word or other software that is can save a docx.  The template language is embedded as Word Field Name.  This is explained further [here].

## Data Objects

Torchlight-Report will replace names identified by `${<name>}` with the content of the model.  The variable `<name>` is identified by the model properties section of the model view.

For example the model 

![torchlight-model](https://raw.githubusercontent.com/archilight/torchlight-report/master/Images/torchlight-model-object.jpg)

would have following attributes: 
* `name` attribute - `Example` 
* `documentation` attribute - `Example view documentation`

The variable name is defined by property `#name` as follows

![torchlight-model](https://raw.githubusercontent.com/archilight/torchlight-report/master/Images/torchlight-model-prop.jpg)

The template would have two field definitions -
```
${example.name}
${example.documentation}
```
This would then generate 
```
Example
Example view documentation
```
The full list of object model accessible through Torchlight-Reports is defined in [Data Model](Data-Model)

## Loops

## Images
 


 