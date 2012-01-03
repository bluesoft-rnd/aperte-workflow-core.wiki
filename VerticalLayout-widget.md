Allows to group other widgets inside a vertical structure.


## Parameters

|**Parameter**|**Type**|**Required**|**Default value**|**Role**|
|:------------|:-------|:----------:|:----------------|:-------|
| caption | String | False | | Value is going to be used as the caption text. |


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