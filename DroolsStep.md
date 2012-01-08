This step implementation is part of [[Drools Step plugin]]. It provides means to invoke a predefined [Drools](http://www.jboss.org/drools) rule. During rule evaluation process instance object and all of it's attributes are available as rule facts. The result is stored in _result_ process variable.


## Parameters

|**Parameter name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:-----------|:----------------|:--------------|
| ruleUrl | String | True | | Resource path of the drools rule _.drl_ source file. If the path is not absolute, it is going to be prepended with _drools.rules.baseurl_ setting from _pt_setting_ table. |


## Example

This example shows how to define a simple Drools rule and use it with jBPM automatic step via DroolsStep. 

```java
package org.aperteworkflow.drools.rule;

import java.util.Map;
import java.lang.Double;
import pl.net.bluesoft.rnd.processtool.model.ProcessInstance;
import pl.net.bluesoft.rnd.processtool.model.ProcessInstanceSimpleAttribute;

global Map result;

rule 'below 5000'
dialect 'mvel'
when
	$pi : ProcessInstance()
	$inAttr : ProcessInstanceSimpleAttribute(key=="estimatedCost", eval(Double.parseDouble(value) <= 5000.0))
then
    result.put("value", "AUTO");
end

rule 'between 5000 and 10000'
dialect 'mvel'
when
	$pi : ProcessInstance()
	$inAttr : ProcessInstanceSimpleAttribute(key=="estimatedCost",
	                    eval(Double.parseDouble(value) > 5000.0 && Double.parseDouble(value) <= 10000.0))
then
    result.put("value", "GROUP");

    ProcessInstanceSimpleAttribute attr = new ProcessInstanceSimpleAttribute();
    attr.setKey("financialAcceptanceGroup");
    attr.setBpmVariableName("financialAcceptanceGroup");
    attr.setValue("GROUP_ACCEPT_QUEUE");
    $pi.addAttribute(attr);
end

rule 'above 10000'
dialect 'mvel'
when
	$pi : ProcessInstance()
	$inAttr : ProcessInstanceSimpleAttribute(key=="estimatedCost", eval(Double.parseDouble(value) > 10000.0))
then
    result.put("value", "MANUAL");

    ProcessInstanceSimpleAttribute attr = new ProcessInstanceSimpleAttribute();
    attr.setKey("financialAcceptanceGroup");
    attr.setBpmVariableName("financialAcceptanceGroup");
    attr.setValue("MANUAL_ACCEPT_QUEUE");
    $pi.addAttribute(attr);
end
```

```xml
<java name="RULES_DECIDE_ACC" g="232,185,221,52"
          class="pl.net.bluesoft.rnd.pt.ext.jbpm.JbpmStepAction"
          method="invoke"
          var="result"
          auto-wire="true"
          cache="false">
        <field name="stepName">
            <string value="DroolsStep"/>
        </field>
        <field name="params">
            <map>
                <entry>
                    <key>
                        <string value="ruleUrl"/>
                    </key>
                    <value>
                        <string value="decideAcc.drl"/>
                    </value>
                </entry>
            </map>
        </field>
        <transition name="to exclusive1" to="exclusive1" g="20,-14"/>
    </java>
```