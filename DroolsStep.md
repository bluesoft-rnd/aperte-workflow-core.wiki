This step implementation is part of [[Drools Step plugin]]. It provides means to invoke a predefined [Drools](http://www.jboss.org/drools) rule. During rule evaluation process instance object and all of it's attributes are available as rule facts. The result is stored in _result_ process variable.


## Parameters

|**Parameter name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:-----------|:----------------|:--------------|
| ruleUrl | String | True | | Resource path of the drools rule _.drl_ source file. If the path is not absolute, it is going to be prepended with _drools.rules.baseurl_ setting from _pt_setting_ table. |


## Example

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