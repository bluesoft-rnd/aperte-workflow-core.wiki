

This widget is part of [[Base Widgets plugin]].


## Attributes

|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:----------:|:----------------|:--------------|
| requestMode| Boolean | False | False |If "requestMode" date "from" cannot be before current date. |

## Permissions

|**Permission name**|**Description**|
|:------------------|:--------------|
| EDIT | Required to edit any form element inside this widget. Otherwise the form element is read only. |


## Examples 

This example demonstrates usage of Caption Panel widget. Please do note, that the screenshot below shows this widget nested inside parent [[VerticalLayout widget]].

```xml
<config.ProcessStateWidget className="CaptionPanel" priority="2">
<attributes>
<config.ProcessStateWidgetAttribute name="caption" value="Example caption panel"/></attributes>
</config.ProcessStateWidget>
```

[[/images/plugin/base-widgets/caption-panel-widget.png]]
