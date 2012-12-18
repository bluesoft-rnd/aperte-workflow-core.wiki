Allows to select on of grouped widgets. Based on value of selector. Mechanism is very simple, if selector value is equals to first element in condition list, then first widget is executed. Selection is based on index number in condtions list.

This widget is part of [[Switch widget plugin]].


## Attributes

|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:----------:|:----------------|:--------------|
| Conditions| String | True| |List of conditions, elements are separated with comma "," |
| SelectorKey| String | True| | Name of the binded variable |


## Children attributes
This widget does not support Children  attributes.


## Elements

|**Element name**|**Type**|**Required**|**Default value**|**Description**|
|:---------------|:-------|:----------:|:----------------|:--------------|
| children | _mixed_ | False | | Definitions of children widgets. |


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

[[/images/plugin/switch-widget/switch.png]]