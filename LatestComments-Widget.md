This widget allows to display latest comments in the process. Unlike [[ProcessComment Widget]] it does not provide way to add new comments, making displayed data read only. 


## Attributes 

|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:----------:|:----------------|:--------------|
| caption | String 
| displayedComments | Integer | False | 1 | Allows to limit the number of displayed comments. |


## Permissions

This widget does not support permissions.


## Examples

This example demonstrates the LatestComments Widget nested inside parent [[VerticalLayout Widget]]. 

```xml
<config.ProcessStateWidget className="VerticalLayout" priority="1">
    <config.ProcessStateWidget className="LatestComments" priority="1">
        <attributes>
            <config.ProcessStateWidgetAttribute name="caption" value="Latest 3 process comments" />
            <config.ProcessStateWidgetAttribute name="displayedComments" value="3" />
        </attributes>
     </config.ProcessStateWidget>
     <!-- other widget definitions ... -->
</config.ProcessStateWidget>
```

[[/images/plugins/base-widgets/latest-process-comments.png]]