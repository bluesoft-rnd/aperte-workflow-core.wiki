This widget allows to capture current system locale and store it inside specific process instance attribute.

This widget is part of [[Base Widgets plugin]].


## Attributes 

|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:----------:|:----------------|:--------------|
| localeKey | String | False | java.util.Locale | The key of process instance attribute where the locale object should be stored |


## Examples

This example demonstrates usage of LocaleCapture widget. Due to its role, this widget renders as an empty area and is not visible to the user.

```xml
<config.ProcessStateWidget className="LocaleCapture" priority="10">
    <attributes>
        <config.ProcessStateWidgetAttribute name="localeKey" value="locale" />
    </attributes>
</config.ProcessStateWidget>
```