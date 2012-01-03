Allows to group other widgets in tab structures, using Vaadin [TabSheet](https://vaadin.com/api/com/vaadin/ui/TabSheet.html) component. For each tab name inside, caption of underlying children component is going to be used.

## Attributes

This widget does not support attributes.

## Permissions

This widget does not support permissions.

## Examples

```xml
<config.ProcessStateWidget className="TabSheet">
	<children>
		<config.ProcessStateWidget className="VerticalLayout" priority="1">
                    <attributes>
                        <config.ProcessStateWidgetAttribute name="caption" value="Submission data"/>
                    </attributes>
		    ...
		</config.ProcessStateWidget>
		<config.ProcessStateWidget className="VerticalLayout" priority="5">
                    <attributes>
                        <config.ProcessStateWidgetAttribute name="caption" value="Process data"/>
                    </attributes>
		    ...
		</config.ProcessStateWidget>
	</children>
</config.ProcessStateWidget>
```

<img src="http://i41.tinypic.com/abkwhg.png"/>