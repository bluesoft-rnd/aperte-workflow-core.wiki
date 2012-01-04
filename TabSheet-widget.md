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
| chrildren | _mixed_ | False | | Definitions of children elements. |


## Permissions

This widget does not support permissions.

## Examples

This example shows how to put together two [[VerticalLayout widgets|VerticalLayout widget]] inside one TabSheet widget.

```xml
<config.ProcessStateWidget className="TabSheet">
    <children>
        <config.ProcessStateWidget className="VerticalLayout" priority="1">
            <attributes>
                <config.ProcessStateWidgetAttribute name="caption" value="Submission data"/>
            </attributes>
            <!--- rest of children widget definition ... --->
        </config.ProcessStateWidget>
        <config.ProcessStateWidget className="VerticalLayout" priority="5">
            <attributes>
                <config.ProcessStateWidgetAttribute name="caption" value="Process data"/>
            </attributes>
            <!--- rest of children widget definition ... --->
        </config.ProcessStateWidget>
    </children>
</config.ProcessStateWidget>
```

[[/images/plugin/base-widgets/tab-sheet-widget.png]]