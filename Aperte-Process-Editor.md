Aperte Process Editor is part of the [[Aperte Modeler Editor window]]. It's focused on providing functionality to edit those process parameters that are directly related to the Aperte Workflow runtime.

Aperte Process Editor is tightly integrated with Aperte Workflow runtime infrastructure. This requires a fully working and running Aperte Workflow installation to be accessible via HTTP to the editor.


## Accessing Aperte Process Editor

Aperte Process Editor can be accessed from the diagram top menu, by clicking it's action button. This is demonstrated below:
[[/images/modeler/process-editor/editor-button.png|alt=Accessing the Aperte Process Editor|frame|align=center]]


## Working with Aperte Process Editor

Upon accessing the editor opens new popup window split into four tabs:

* Process permissions
* Process definition 
* Process queues
* Process messages
* Dictionary
* Other

[[/images/modeler/process-editor/editor-popup.png|alt=Aperte Process Editor tabs|frame|align=center]]


## Process permissions

The process permissions tab allows to define and edit permissions for the process definition. For each possible permission a separate horizontal component is displayed, consisting of: its name, description and editable list of roles. 

Although a default set of roles loaded from Liferay Portal installation is always present, one can also define own roles. Furthermore every role can contain regexp expressions in standard Java syntax, that is going to be evaluated at runtime.  

[[/images/modeler/process-editor/process-permissions.png|alt=Selecting role from predefined set|frame|align=center]]

[[/images/modeler/process-editor/process-permissions-custom-role.png|alt=Defining custom role, press Enter to accept|frame|align=center]]


## Process definition

This tab allows to input both the process description and commentary. Those values are not necessary however it's a good idea to provide them because they will be used to display the process to the user, and generated defaults may not always adequate.

[[/images/modeler/process-editor/process-definition.png|alt=Providing process description and commentary|frame|align=center]]


## Process queues

The process queues tab allows to define queues used for process' task assignment and segregation. For each queue a separate horizontal component is displayed, consisting of queue name, editable description and editable list of roles. 

The role list behavior is similar to process permissions tab, however here every added role must decided if its allowed or disallowed inside the queue. This is achieved with with the _browsing allowed_ checkbox.

[[/images/modeler/process-editor/process-queues.png|alt=Subscription queue with all roles, except for Guest, allowed to browse it|frame|align=center]]


## Process messages

The process messages tab provides a simple properties editor that can be used to internationalize strings used by the process. Please remember that when providing input one should obey the [Java Properties](http://docs.oracle.com/javase/1.6/docs/api/java/util/Properties.html) format and rules. Although the properties are always encoded in US-ASCII the editor allows to enter UTF-8 characters, taking care of proper escaping and conversion to \uXXX syntax. 

Each nested tab represents one particular set of language translations.

[[/images/modeler/process-editor/processEditorMessages.png|alt=Process messages editor with UTF-8 characters|frame|align=center]] 

## Dictionary

This tab provides editor that can be used to build dictionary with support of i18n. For more info see: [[Creating process dictionary with process editor]]

[[/images/modeler/process-editor/processEditorDictionary.png|alt=Process Dictionary editor |frame|align=center]] 

## Other

This tab contains all the little things that were to small to give them their own window. Currently one can edit here:

* Process logo icon 
* ClassTaskIteam
 
[[/images/modeler/process-editor/other.png|alt=Custom process logo icon|frame|align=center]] 