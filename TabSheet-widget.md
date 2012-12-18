Allows to group other widgets in tab structures, using Vaadin [TabSheet](https://vaadin.com/api/com/vaadin/ui/TabSheet.html) component. For each children widget a separate tab is going to be constructed. Some of the children widget attributes may be used to customize the tabs.

This widget is part of [[Base Widgets plugin]].


## Attributes

This widget does not support attributes.


## Children attributes

|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:----------:|:----------------|:--------------|
| caption | String | False | | Allows to set the caption text, displayed as the tab name |


## Elements

|**Element name**|**Type**|**Required**|**Default value**|**Description**|
|:---------------|:-------|:----------:|:----------------|:--------------|
| children | _mixed_ | False | | Definitions of children widgets. |


## Permissions

This widget does not support permissions.

## Examples

This example shows how to put together two [[VerticalLayout widgets|VerticalLayout widget]] inside one TabSheet widget.

```xml
<config.ProcessStateWidget className="SwitchWidgets" priority="2">
<attributes>
<config.ProcessStateWidgetAttribute name="conditions" value="first,second"/><config.ProcessStateWidgetAttribute name="selectorKey" value="selectorKey"/></attributes>
<children>
<config.ProcessStateWidget className="CaptionPanel" priority="2">
</config.ProcessStateWidget>
<config.ProcessStateWidget className="CmisDocumentList" priority="3">
</config.ProcessStateWidget>
</children>
</config.ProcessStateWidget>
```

[[/images/plugin/base-widgets/tab-sheet-widget.png]]