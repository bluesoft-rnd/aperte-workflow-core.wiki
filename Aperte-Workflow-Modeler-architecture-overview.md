This article provides a high level view at Aperte Workflow Modeler architecture, including its relation to Aperte Workflow runtime environment. It covers most of the important aspects and design goals of the  application, therefore it should be a good starting point for any developer planning to work with the modeler.


## Architecture overview

First ,take a closer look at the following diagram, as it highlights all the topics we will bring in this article. 

[[/images/modeler/architecture/overview-modeler.png|frame|align=center]]


As shown, Aperte Workflow Modeler at its core utilizes [Signavio Core Components](http://code.google.com/p/signavio-core-components/) library. This library provides firm foundations for creating online graphical process editors in BPMN 2.0 notation. To customize some behaviors few changes were introduced in the library itself and a separate build configuration was prepared. To review those modifications, please visit [the project github repository](https://github.com/bluesoft-rnd/signavio-core-mirror).

To leverage pluggable software model provided by the Aperte Workflow runtime environment, modeler actively communicates with it via HTTP protocol. Although not ideal, that kind of interaction allows to provide the user with all the plugin metadata, currently available in the environment. This greatly simplifies the most consuming part of process development in Aperte Workflow, like creation of GUI in user tasks and configuration of automatic step actions.

This metadata is presented to the user in form of custom editor windows, mainly [[Aperte Activity Editor]], [[Aperte Process Editor]] and [[Aperte Step Editor]]. Please do note, that those editors are deployed as part of runtime environment as they are not bundled with the modeler application.  
