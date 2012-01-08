This step implementation is part of [[Drools Step plugin]]. It provides means to invoke a predefined [Drools](http://www.jboss.org/drools) rule. During rule evaluation process instance object and all of it's attributes are available as rule facts. The result is stored in _result_ process variable.


## Parameters

|**Parameter name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:-----------|:----------------|:--------------|
| ruleUrl | String | True | | Resource path of the drools rule _.drl_ source file. If the path is not absolute, it is going to be prepended with _drools.rules.baseurl_ setting from _pt_setting_ table. |


## Example

```xml
package pl.net.bluesoft.awf.rule.financialacc;

import java.util.Map;
import java.lang.Double;
import pl.net.bluesoft.rnd.processtool.model.ProcessInstance;
import pl.net.bluesoft.rnd.processtool.model.ProcessInstanceSimpleAttribute;

global Map result;

rule 'below 10000'
dialect 'mvel'
when
	$pi : ProcessInstance()
	$inAttr : ProcessInstanceSimpleAttribute(key=="estimatedCost", eval(Double.parseDouble(value) <= 10000.0))
then
    result.put("logEntry", "process.log.ext.financial.below_10000");
    result.put("value", "AUTO_ACCEPT");
end

rule 'between 10000 and 100000'
dialect 'mvel'
when
	$pi : ProcessInstance()
	$inAttr : ProcessInstanceSimpleAttribute(key=="estimatedCost",
	                    eval(Double.parseDouble(value) > 10000.0 && Double.parseDouble(value) <= 100000.0))
then
    result.put("logEntry", "process.log.ext.axa.financial.10000_100000");
    result.put("value", "GROUP");
    ProcessInstanceSimpleAttribute attr = new ProcessInstanceSimpleAttribute();
    attr.setKey("financialAcceptanceGroup");
    attr.setBpmVariableName("financialAcceptanceGroup");
    attr.setValue("FINANCIAL_ACCEPT_QUEUE");
    $pi.addAttribute(attr);
end

rule 'above 100000'
dialect 'mvel'
when
	$pi : ProcessInstance()
	$inAttr : ProcessInstanceSimpleAttribute(key=="estimatedCost", eval(Double.parseDouble(value) > 100000.0))
then
    result.put("logEntry", "process.log.ext.financial.above_100000");
    result.put("value", "USER");
    ProcessInstanceSimpleAttribute attr = new ProcessInstanceSimpleAttribute();
    attr.setKey("financialAcceptanceUser");
    attr.setBpmVariableName("financialAcceptanceUser");
    attr.setValue("bbabacki");
    $pi.addAttribute(attr);
end

```

```xml
<java name="RULES_DECIDE_SUBST_ACC" g="232,185,221,52"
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
                        <string value="file:///home/awf/aperte/awf-poc/osgi-plugins/axa-procurement-process/src/main/resources/rules/decideSubstAcc.drl"/>
                    </value>
                </entry>
            </map>
        </field>
        <transition name="to exclusive1" to="exclusive1" g="20,-14"/>
    </java>
```