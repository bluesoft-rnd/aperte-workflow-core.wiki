Allows to group other widgets inside a vertical structure.


## Attributes

|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:----------:|:----------------|:--------------|
| caption | String | False | | Allows to set the caption text |


## Permissions

This widget does not support permissions


## Examples

```xml
<config.ProcessStateWidget className="VerticalLayout" priority="5">
	<attributes>
		<config.ProcessStateWidgetAttribute name="caption" value="Process data"/>
	</attributes>
	<children>
		<config.ProcessStateWidget className="LiferayUserData" priority="10">
			...
		</config.ProcessStateWidget>
		<config.ProcessStateWidget className="ProcessHistory" priority="98">
			...
		</config.ProcessStateWidget>
		<config.ProcessStateWidget className="ProcessComments" priority="99">
			....
		</config.ProcessStateWidget>
	</children>
</config.ProcessStateWidget>
```