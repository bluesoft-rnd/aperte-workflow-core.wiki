This step implementation is part of [[Drools Step plugin]]. It provides means to invoke a predefined [Drools](http://www.jboss.org/drools) rule. During rule evaluation process instance object and all of it's attributes are available as rule facts. This not only provides an easy way to read process information, but also allows rules to set new attributes, if something more than just one atomic rule result is desired. The rule result is stored inside _result_ process variable.


## Parameters

|**Parameter name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:-----------|:----------------|:--------------|
| ruleUrl | String | True | | Resource path of the drools rule _.drl_ source file. If the path is not absolute, it is going to be prepended with _drools.rules.baseurl_ setting from _pt_setting_ table. |


## Example

This example shows how to define a new Drools rule and use it as jBPM automatic step with DroolsStep. This simple rule shown below, provides a decision mechanism for processing monetary transactions. After evaluating the _estimatedCost_ process attribute the result value can be set to _AUTO_, _GROUP_ or _MANUAL_ string literal. In two latter casses a new process attribute is going to be set.

###### rule source file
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



###### automatic step implementation source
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
                <key><string value="ruleUrl"/></key>
                <value><string value="decideAcc.drl"/></value>
            </entry>
        </map>
    </field>
    <transition name="to exclusive1" to="exclusive1" g="20,-14"/>
</java>
```