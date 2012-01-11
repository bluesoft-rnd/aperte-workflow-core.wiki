This article serves as basic overview for diagram constructs that are supported by Aperte Workflow Modeler. Both BPMN 2.0 and Aperte Workflow specific functionality is described here.


# BPMN 2.0 constructs


## Events

Events provide a way for reacting to particular lifetime situations that can arise during process execution. In BPMN 2.0 events are represented by circles on the diagram.


### Start event

Start event marks the entry point for the process. No incoming sequence flow is allowed to that type of event. On the diagram start event is represented by circle with thin borders.

Currently Aperte Workflow Modeler supports only _none_ process start events. _None_ start event indicates that Aperte Workflow engine is not aware how the process is started, leaving this operation to other components e.g. Aperte Workflow plugins that call the engine API.

<center>
[[/images/modeler/constructs/start.png]]
</center>


### End event

End event marks the exit point in the process. Upon reaching that kind of event, process result is returned. No outgoing sequence flow is allowed from that type of event. On the diagram end event is represented by circle with thick borders.

Currently Aperte Workflow Modeler supports only _none_ process end event. _None_ end event means that the returned value is not  distinguished by the Aperte Workflow engine and its interpretation is yet to be decided.


<center>
[[/images/modeler/constructs/end.png]]
</center>



## Gateways

Gateways are used to split, join or recombine the sequence flow inside the process. 


### Data based XOR gateway

When splitting, it routes the sequence flow to exactly one of the outgoing branches based on conditions. When merging, it awaits one incoming branch to complete before triggering the outgoing flow.


### Parallel gateway

When used to split sequence flow, all outgoing branches are activated simultaneously. When merging parallel branches it waits for all incoming branches to complete before triggering the outgoing flow.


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

