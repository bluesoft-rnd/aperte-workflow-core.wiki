Scripting feature allows to enhance [[ProcessData widget]] elements with dynamic behaviour, e.g. hide or show them depending on user input.

## Scripting engines

In order to enable scripting, there should be installed [[Scripting plugin]] and at least one engine plugin. At the moment, supported are languages:

* [Groovy](http://groovy.codehaus.org/)
* [Drools](http://www.jboss.org/drools)

## Script source code

Script code could be provided via URL to external resource or entered directly (if URL is not specified).   Please note that in first case, only URL is stored in process definition - source code is loaded every time script is run.

## Script input

Script has access to argument map, containing:

* objects of [WidgetElement](https://github.com/bluesoft-rnd/aperte-workflow-core/wiki/ProcessData-simple-form-elements) class, with its _id_ property as a key (has to be not null and unique in scope of the widget)
* [ProcessInstance](https://github.com/bluesoft-rnd/aperte-workflow-core/blob/master/core/model/src/main/java/pl/net/bluesoft/rnd/processtool/model/ProcessInstance.java) object, identified by "process" key

WidgetElement class represents properties of basic widget elements, like forms fields and layouts.  ProcessInstance e.g. allows access also to not bound process attributes.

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

