Scripting feature allows to enhance [[ProcessData widget]] elements with dynamic behaviour, e.g. hide or show them depending on user input.

## Scripting engines

In order to enable scripting, there should be installed [[Scripting plugin]] and at least one engine plugin. At the moment, supported are languages:

* [Groovy](http://groovy.codehaus.org/)
* [Drools](http://www.jboss.org/drools)

## Script source code

Script code could be provided via URL to external resource or entered directly (if URL is not specified).   Please note that in first case, only URL is stored in process definition - source code is loaded every time script is run.

## Script input

Script has access to argument map, containing:

* objects of [WidgetElement](https://github.com/bluesoft-rnd/aperte-workflow-core/blob/master/plugins/base-widgets/src/main/java/pl/net/bluesoft/rnd/processtool/ui/basewidgets/xml/jaxb/WidgetElement.java) class, with its _id_ property as a key (has to be not null and unique in scope of the widget)
* one object of [ProcessInstance](https://github.com/bluesoft-rnd/aperte-workflow-core/blob/master/core/model/src/main/java/pl/net/bluesoft/rnd/processtool/model/ProcessInstance.java) class, identified by "process" key

WidgetElement class represents properties of basic widget elements, like forms fields and layouts.  ProcessInstance allows access to process attributes.

## Sample code

Widget definition

    <widgetsDefinition>
      <radioSelect fullSize="false" undefinedSize="false" readonly="false" id="select" dynamicValidation="true" defaultSelect="0" required="false">
        <item key="1" value="One-way"/>
        <item key="2" value="Round-trip"/>
      </radioSelect>
        <form>
          <date bind="departureDate" readonly="false" caption="Departure date" id="dd" dynamicValidation="false" format="dd-MM-yyyy" required="true"/>
          <date bind="returnDate" readonly="false" caption="Return" id="rd" visible="false" dynamicValidation="false" format="dd-MM-yyyy" required="false"/>
        </form>
    </widgetsDefinition>

Script code (in groovy)

```groovy
if(select.getValue().equals("1"))
   rd.setVisible(false)
if(select.getValue().equals("2"))
   rd.setVisible(true)
```

