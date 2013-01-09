Button showing cancel warning. It is useful for transitions which cancels process. This button bypass validation(If you cancel, you don't need to check a form).



## Attributes

## Attributes

All the attributes are the same as in [[Default]], except:

|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:----------:|:----------------|:--------------|
| mustAddComment| Boolean| False | False | If after confirming cancel of process, user should fill comment(true or false) 


## Examples

This example demonstrates usage of Cancel task button. .

```xml
<actions>
<config.ProcessStateAction bpmName="OK" buttonName="CancelTaskButton" styleName="" mustAddComment="true" skipSaving="false" autoHide="false" priority="1" description="" askForCommentKey="" notification="" label="" actionType="" markProcessImportant=""  >
</config.ProcessStateAction>
</actions>
```

[[/images/plugin/base-widgets/buttons/cancelButton.png]]