Like in most of the BPM solutions, business process in Aperte Workflow is composed out of states and transitions between them. Aperte Workflow is built on this stable foundation while also extending it with features provided by 3rd party frameworks like Vaadin or Liferay. 

This tutorial will show you how to create a simple process with both human and automated tasks and then deploy it onto existing Aperte Workflow installation. 

## Create new Maven project

Because your process will be distributed as an OSGi bundle, you won't be able to run it directly from the IDE. That's why it's convenient to set up the project with automatic build system. 

1. Select _New > Other ..._, pick _Maven Project_ and press Next
2. Currently there are no predefined archetypes for Aperte Workflow bundles so check _Create Simple Project (skip archetype selection)_ and press Next.
3. Enter artifact properties: groupId _org.aperteworkflow_, artifactId _tutorial-process_, version _0.1_ and press Finish.<br/><img src="http://i42.tinypic.com/1giyxg.png" /> 
4. Create new package _org.aperteworkflow.tutorial.process_ inside _src/main/resources_ source folder.
5. Open the pom.xml file and add configuration for maven-bundle-plugin. The configuration is shown here 
```xml
<plugin>
    <groupId>org.apache.felix</groupId>
    <artifactId>maven-bundle-plugin</artifactId>
    <extensions>true</extensions>
    <version>2.1.0</version>
    <configuration>
        <instructions>
            <Bundle-Name>Tutorial Process</Bundle-Name>
            <Bundle-SymbolicName>org.aperteworkflow.tutorial.process</Bundle-SymbolicName>
            <Bundle-Version>0.1</Bundle-Version>
            <Import-Package>org.osgi.framework</Import-Package>
            <ProcessTool-Process-Deployment>
                org.aperteworkflow.tutorial.process
            </ProcessTool-Process-Deployment>
        </instructions>
    </configuration>
</plugin>
```

## Create process definition

Although jPDL can be written by hand, here we are going to use Eclipse IDE with jBPMv4 GPD plugin. This approach does not require knowledge of jPDL syntax and is pretty straightforward.

1. Select _New > Other ..._, pick _jBPM4 Process Definition_ from the list and press Next.
2. Name the file _processdefinition.jpdl.xml_ and press Finish.
3. Open the file _processdefinition.jpdl.xml_ by double clicking it. That should open a new, empty jBPM jPDL4 Editor tab: <img src="http://i39.tinypic.com/2rpqvqo.png"/>
4. Select _Start_ block from Components palette and add it to the diagram.
5. Now select _Task_ block and add it to the diagram. Rename it to ENTER_DATA.
6. Repeat previous step with another _Task_ block, this time renaming it to REVIEW_DATA. 
7. Select _End_ symbol and add it to the diagram. 
8. Connect all the previously used blocks with transitions. The result should look like that: <br/><img src="http://i39.tinypic.com/35chnpc.jpg"/>
9. Change the process name to _tutorialprocess_ <br/><img src="http://i40.tinypic.com/1628byw.jpg"/>
10. Switch to source view
11. In the task with _name="ENTER_DATA"_ specify new asignee attribute <br/><code>assignee="#{initiator}"</code>
12. Create new swimline element for the _REQUEST_QUEUE_ queue <br/><code><swimlane candidate-groups="REQUEST_QUEUE" name="REVIEW"/></code>


## Create queue configuration

This tutorial process demonstrates basic use of task queues. One queue with the name REQUEST_QUEUE will be used.

1. Create new _queues-config.xml_ file under the _org.aperteworkflow.tutorial.process_ package. 
2. Choose the parent folder _src/main/resources/org/aperteworkflow/tutorial/process_, name the file _queues-config.xml'_ and press Finish.
4. Open the file _queues-config.xml_ by double clicking it.
5. Create one queue definition with the name REQUEST_QUEUE. The configuration is shown below
```xml
<?xml version="1.0" encoding="UTF-8"?>
<list>
    <config.ProcessQueueConfig name="REQUEST_QUEUE" description="Submissions">
        <rights>
            <config.ProcessQueueRight roleName=".*" browseAllowed="true"/>
        </rights>
    </config.ProcessQueueConfig>
</list>
```

## Create task configuration

1. Create new _processtool-config.xml_ file under the _org.aperteworkflow.tutorial.process_ package.
2. Create new root element _config.ProcessDefinitionConfig_ and supply arguments to match the process name provided in jPDL file.
```xml
<?xml version="1.0" encoding="UTF-8"?>
<config.ProcessDefinitionConfig
            bpmDefinitionKey="tutorialprocess"
            description="Tutorial Process"
            processName="tutorialprocess">
</config.ProcessDefinitionConfig>
```
3. Create new state definition with name ENTER_DATA. As one may guess, it's name matches the name of the task.
```xml
<?xml version="1.0" encoding="UTF-8"?>
<config.ProcessDefinitionConfig
            bpmDefinitionKey="tutorialprocess"
            description="Tutorial Process"
            processName="tutorialprocess">
    <states>
        <config.ProcessStateConfiguration description="Provide details" name="ENTER_DATA">
            <commentary><![CDATA[Please provide data]]></commentary>
            <widgets>
               
            </widgets>
            <actions>

            </actions>
        </config.ProcessStateConfiguration>
    </states>
</config.ProcessDefinitionConfig>
```

4. Define new actions and which widgets will be used to render the interface. Entire step configuration is shown here
```xml
<?xml version="1.0" encoding="UTF-8"?>
<config.ProcessDefinitionConfig
            bpmDefinitionKey="tutorialprocess"
            description="Tutorial Process"
            processName="tutorialprocess">
    <states>
        <config.ProcessStateConfiguration description="Provide details" name="ENTER_DATA">
            <commentary><![CDATA[Please provide data]]></commentary>
            <widgets>
                <config.ProcessStateWidget className="VerticalLayout" priority="1">
                    <attributes>
                        <config.ProcessStateWidgetAttribute name="caption" value="Enter the data" />
                    </attributes>
                    <children>
                        <config.ProcessStateWidget className="ProcessData" priority="15">
                            <permissions>
                                <config.ProcessStateWidgetPermission priviledgeName="EDIT" roleName=".*" />
                            </permissions>
                            <attributes>
                                <config.ProcessStateWidgetAttribute name="caption" value="Your details" />
                                <config.ProcessStateWidgetAttribute name="widgetsDefinition">
                                    <value><![CDATA[
                                    <widgetsDefinition>
                                    <input caption="First name" bind="first_name" width="100%" required="true"/>
                                    <input caption="Last name" bind="last_name" width="100%" required="true"/>
                                    <text caption="Few words about you" bind="info" width="100%" required="true"/>
                                    </widgetsDefinition>
                                    ]]></value>
                                </config.ProcessStateWidgetAttribute>
                            </attributes>
                        </config.ProcessStateWidget>
                    </children>
                </config.ProcessStateWidget>
            </widgets>
            <actions>
                <config.ProcessStateAction bpmName="to REVIEW_DATA"
                                       label="Continue" description="Confirm data and process with data review"
                                       priority="10" autohide="true">
                    <permissions>
                        <config.ProcessStateActionPermission roleName=".*" />
                    </permissions>
                </config.ProcessStateAction>
            </actions>
        </config.ProcessStateConfiguration>
    </states>
</config.ProcessDefinitionConfig>
```
