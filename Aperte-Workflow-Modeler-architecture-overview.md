This article provides a high level view at Aperte Workflow Modeler architecture, including its relation to Aperte Workflow runtime environment. It covers most of the important aspects and design goals of the  application, therefore it should be a good starting point for any developer planning to work with the modeler.


## Architecture overview

First ,take a closer look at the following diagram, as it highlights all the topics we will bring in this article. 

[[/images/modeler/architecture/overview-modeler.png|frame|align=center]]


## Components overview

As shown, Aperte Workflow Modeler at its core utilizes [Signavio Core Components](http://code.google.com/p/signavio-core-components/) library. This library provides firm foundations for creating online graphical process editors in BPMN 2.0 notation. To customize some behaviors few changes were introduced in the library itself and a separate build configuration was prepared. To review those modifications, please visit [the project github repository](https://github.com/bluesoft-rnd/signavio-core-mirror). 

Most of the process modeling takes place on the client side, inside the web browser. However some features require dedicated server side mechanisms, e.g. saving the process model or process deployment. Those kind of operations are handled by separate servlet code, either by Signavio Core Components or modeler.

To leverage pluggable software model provided by the Aperte Workflow runtime environment, modeler actively communicates with it via HTTP protocol. Although not ideal, that kind of interaction allows to provide the user with all the plugin metadata, currently available in the environment. This greatly simplifies the most consuming parts of process development in Aperte Workflow, like creation of GUI in user tasks or automatic step configuration.

To visualize plugin metadata a set of custom editor windows is available, mainly [[Aperte Action Editor]], [[Aperte Process Editor]] and [[Aperte Step Editor]]. Please do note, that those editors are deployed as part of runtime environment and only accessed by the modeler.


## Security  overview

To secure the communication with the runtime environment, Aperte Workflow Modeler uses token exchange mechanism. This allows to authenticate the user inside the runtime environment with his or her Liferay Portal credentials and return the security information back to the modeler. This approach greatly increases portability and doesn't require additional tools like Central Authentication Service or Tomcat Valves.

Authentication mechanism is based on BASIC access method, available in all the modern web browsers.
