Displays process history entries stored inside _pt_process_instance_log_ table.


## Attributes

|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:----------:|:----------------|:--------------|
| caption | String | False | | Allows to set the widget caption text. |
| table | Boolean | False | False | If set to true, the content will be displayed using Vaadin [Table](https://vaadin.com/api/com/vaadin/ui/Table.htm) component. Otherwise multiple [Label](https://vaadin.com/api/com/vaadin/ui/Label.htm) components will be used. |


## Permissions

This widget does not support permissions.


## Examples 

```xml
<config.ProcessStateWidget className="ProcessHistory" priority="98">
    <permissions>
        <config.ProcessStateWidgetPermission priviledgeName="VIEW" roleName=".*"/>
    </permissions>
    <attributes>
        <config.ProcessStateWidgetAttribute name="caption" value="Process history"/>
    </attributes>
</config.ProcessStateWidget>
```

<img src="http://i41.tinypic.com/261gi0h.png"/>
