A start event is used on process diagrams to mark the entry point for the business process. Because of that, no incoming sequence flow is allowed to that type of event. On the diagram start event is represented by circle with thin borders.

## Types of start events

### None (Untyped)

Currently Aperte Workflow Modeler supports only _none_ process start events. _None_ start event indicates that Aperte Workflow engine is not aware how the process is started, leaving this operation to other components e.g. Aperte Workflow plugins that call the engine API.

<center>
[[/images/modeler/constructs/start.png]]
</center>