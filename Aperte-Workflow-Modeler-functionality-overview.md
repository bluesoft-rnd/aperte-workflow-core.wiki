This article serves as basic overview for diagram constructs that are supported by Aperte Workflow Modeler. Both BPMN 2.0 and Aperte Workflow specific functionality is described here.


# BPMN 2.0 constructs


## Events

Events provide a way for reacting to particular lifetime situations that can arise during process execution. In BPMN 2.0 events are represented by circles on the diagram.


### Start event

Start event marks the entry point for the process. Currently Aperte Workflow Modeler supports only _none_ process start events. _None_ start event indicates that Aperte Workflow engine is not aware how the process is started, leaving this operation to other components e.g. Aperte Workflow plugins that call the engine API.

[[/images/modeler/constructs/start.png]]


### End event

End event marks the exit point in the process. Upon reaching that type of event a value is returned from the process. Currently Aperte Workflow Modeler supports only _none_ process end event. _None_ end event means that the returned value is not specified and not distinguished by the Aperte Workflow engine.

[[/images/modeler/constructs/end.png]]



## Gateways

### XOR Gateway

### Parallel Gateway


## Lane


## Pool


## Sequence flow


## Tasks

### Human task

### Automatic task


# Aperte Workflow constructs


## Steps


## Queues


## Widgets

