Scripting feature allows to enhance [[ProcessData widget]] elements with dynamic behaviour, e.g. hide or show them depending on user input.

## Scripting engines

In order to enable scripting, there should be installed [[Scripting plugin]] and at least one engine plugin. At the moment, supported are languages:

* [Groovy](http://groovy.codehaus.org/)
* [Drools](http://www.jboss.org/drools)

## Script source code

Script code could be provided via URL to external resource or entered directly (if URL is not specified).   Please note that in first case, only URL is stored in process definition - source code is loaded every time script is run.

## Script arguments

Script has access to argument map, containing:

* [WidgetElement](https://github.com/bluesoft-rnd/aperte-workflow-core/blob/master/plugins/base-widgets/src/main/java/pl/net/bluesoft/rnd/processtool/ui/basewidgets/xml/jaxb/WidgetElement.java) objects, with its _id_ property as a key (has to be defined). Those objects represents ProcessData form elements: [containers](https://github.com/bluesoft-rnd/aperte-workflow-core/wiki/ProcessData-container-form-elements) and [simple elements](https://github.com/bluesoft-rnd/aperte-workflow-core/wiki/ProcessData-simple-form-elements). 
* [ProcessInstance](https://github.com/bluesoft-rnd/aperte-workflow-core/blob/master/core/model/src/main/java/pl/net/bluesoft/rnd/processtool/model/ProcessInstance.java) object, which contains all of the process attributes. In argument map identified by "process" key.

WidgetElement class represents properties of basic widget elements, like forms fields and layouts. Properties of this elements are described in [ProcessData Widget documentation](https://github.com/bluesoft-rnd/aperte-workflow-core/wiki/ProcessData-simple-form-elements).  

## Example

Widget definition below renders option group select (radio buttons) and two date fields:

    <widgetsDefinition>
        <form>
          <radioSelect id="select" dynamicValidation="true" defaultSelect="0">
            <item key="1" value="One-way"/>
            <item key="2" value="Round-trip"/>
          </radioSelect>
          <date bind="departureDate" readonly="false" caption="Departure date" id="dd" format="dd-MM-yyyy"/>
          <date bind="returnDate" caption="Return" id="rd" visible="false" format="dd-MM-yyyy"/>
        </form>
    </widgetsDefinition>

This groovy snippet shows/hides the second date field, depending on selected option:

```groovy
if(select.getValue().equals("1"))
   rd.setVisible(false)
if(select.getValue().equals("2"))
   rd.setVisible(true)
```

