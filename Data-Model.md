This section defines the Archi data model than can be access from the template language.

## View Object 

The Archimate data model is access via properties set for a view.  This provides access to a `<view>` object, which has the following properties:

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

 