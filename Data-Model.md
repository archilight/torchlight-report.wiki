This section defines the Archi data model than can be access from the [template](Developers-Guide) language.

## View Object 

The Archimate data model is accessed via properties set for a view.  This provides access to a `<view>` object, which has the following properties:

|Property|Description|
|---|---|
|`<view>.name`| Contents of the view name attribute. |
|`<view>.documentation`| Contents of the view documentation attribute. |
|`<view>.children` | List of `<view>` objects are are children of the view (only for folders views) |
|`<view>.elements` | List of `<view>` objects that define all the archimate element contained in the view|

The `<view>` object is set and controlled via Archi properties as follows:

|Property|Description|
|---|---|
|`#name`|Defined the value of a `<view>` object|
|`#element`| Restricts the list of element objects to those name by the value of `#element' for example `BusinessFunction` would only contain the `Business Function` objects contained in the view.|

## Image Object
Torchlight report will output the contents of a view as .PNG image.  This can be automatically inserted via an image placeholder and bookmark in the template.

The image placeholder name is set via a Archi property as follows:

|Property|Description|
|---|---|
|`#image`|Defined the value of a image bookmark used in the template|

The images are sized to fit a width of `550` pixels. 

## Error Handling

The Torchlight-Report will report an error if a template contains a variable that is not defined in an archimate model.  To ignore these errors, the name can be escaped with an `!` mark.  For example `example!` or `(example.name)!`.