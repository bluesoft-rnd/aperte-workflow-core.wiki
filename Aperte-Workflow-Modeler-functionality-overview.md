This article serves as basic overview for diagram constructs that are supported by Aperte Workflow Modeler. Both BPMN 2.0 and Aperte Workflow specific functionality is described here.


# BPMN 2.0 constructs


## Events

Events provide a way for reacting to particular lifetime situations that can arise during process execution. In BPMN 2.0 events are represented by circles on the diagram.


[[Start event]]
[[End event]]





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

