Aperte Process Editor is part of the [[Aperte Workflow Modeler Editor window]]. It's focused on providing functionality to edit those process parameters that are directly related to the Aperte Workflow runtime.

Aperte Process Editor is tightly integrated with Aperte Workflow runtime infrastructure. This requires a fully working and running Aperte Workflow installation to be accessible via HTTP to the editor.


## Accessing Aperte Process Editor

Aperte Process Editor can be accessed from the diagram top menu, by clicking it's action button. This is demonstrated below:
[[/images/modeler/process-editor/editor-button.png|alt=Accessing the Aperte Process Editor|frame|align=center]]


## Working with Aperte Process Editor

Upon accessing the editor opens new popup window split into four tabs:

* Process permissions 
* Process queues
* Process messages
* Other

[[/images/modeler/process-editor/editor-popup.png|alt=Aperte Process Editor tabs|frame|align=center]]


## Process permissions

Process permissions tab allows to define the permissions for the process definition. For each possible permission a separate horizontal component is displayed, consisting of permission name, description and editable list of roles associated with this permission. Although a default set of roles loaded from Liferay Portal installation is always present, one can define own roles by typing custom text. Furthermore this text can contain regexp expressions in standard Java syntax.  

[[/images/modeler/process-editor/process-permissions.png|alt=Selecting role from predefined set|frame|align=center]]

[[/images/modeler/process-editor/process-permissions-custom-role.png|alt=Defining custom role, press Enter to accept|frame|align=center]]


## Process queues

Process queues tab allows to define queues used for process' task assignment and segregation. For each queue a separate horizontal component is displayed, consisting of queue name, editable description and editable list of roles associated with the queue. Furthermore, for every added role one can decided if its allowed or disallowed inside the queue, with the _browsing allowed_ option.

[[/images/modeler/process-editor/process-queues.png|alt=Subscription queue with all roles, except for Guest, allowed to browse it|frame|align=center]]


## Process messages

Process messages tab provides a simple properties editor that can be used to internationalize strings used by the process. Please remember that one should keep the [Java Properties](http://docs.oracle.com/javase/1.6/docs/api/java/util/Properties.html) format and rule. Although the properties are always encoded in US-ASCII the editor allows to enter UTF-8 characters, so feel free to use them.

[[/images/modeler/process-editor/process-messages.png|alt=Procecss messages editor with UTF-8 characters|frame|align=center]] 
 

 

