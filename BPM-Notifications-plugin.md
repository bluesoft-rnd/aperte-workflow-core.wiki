BPM Notifications plugin introduces email notifications, that can be sent to Aperte Workflow users when process state is changed. Entire implementation is based on BPM engine events and external configuration. That way no additional modifications are necessary inside process definitions, cutting down the cost of possible failures and integration tests when change in notification behaviour is required. 


=== Plugin capabilities ===

* Sending email notifications to any email addresses.
* Matching process names with regular expression.
* Matching process states with regular expression.
* Independence from any specific mail vendor or protocol, by using the [http://www.oracle.com/technetwork/java/javamail/index.html Java Mail API].
* Advanced text formatting and transformations, by utilizing the [http://freemarker.sourceforge.net Freemarker] template engine.


=== Plugin downloads ===

The plugin source code can be obtained from its Aperte Workflow [https://github.com/bluesoft-rnd/aperte-workflow-core/tree/master/plugins/bpm-notifications/ github repository].

Compiled version can be downloaded with Aperte Workflow Bundle from [http://sourceforge.net/projects/aperteworkflow/ sourceforge repository].


=== Plugin installation ===

Copy the plugin jar into your existing Aperte Workflow installation. Place it into bundle installation directory. If not changed in PluginServlet init parameters it should be either ''${aperte.workflow.home}/osgi-plugins'' or ''${liferay.home}/osgi-plugins''.


=== Plugin configuration ===

==== Database configuration ====

Plugin runtime configuration is based on following database tables. Because the plugin uses Hibernate as DB abstraction layer the types of the fields were listed as Java or JPA types.


; pt_ext_bpm_notify_config

{|style="border-collapse: separate; border-spacing: 0; border-width: 1px; border-style: solid; border-color: #000; padding: 0"
|-
!style="border-style: solid; border-width: 0 1px 1px 0"| Column name
!style="border-style: solid; border-width: 0 0 1px 0"| Type
!style="border-style: solid; border-width: 0 0 1px 0"| Required
!style="border-style: solid; border-width: 0 0 1px 0"| Role
|-
|style="border-style: solid; border-width: 0 1px 0 0"| id
|style="border-style: solid; border-width: 0"| Long
|style="border-style: solid; border-width: 0"| True
|style="border-style: solid; border-width: 0"| Primary key
|-
|style="border-style: solid; border-width: 0 1px 0 0"| active
|style="border-style: solid; border-width: 0"| Boolean
|style="border-style: solid; border-width: 0"| True
|style="border-style: solid; border-width: 0"| Should this configuration be evaluated by plugin
|-
|style="border-style: solid; border-width: 0 1px 0 0"| notifyEmailAddresses
|style="border-style: solid; border-width: 0"| String
|style="border-style: solid; border-width: 0"| False
|style="border-style: solid; border-width: 0"| Comma separated list of e-mail addresses to notify 
|-
|style="border-style: solid; border-width: 0 1px 0 0"| notifyTaskAssignee
|style="border-style: solid; border-width: 0"| Boolean
|style="border-style: solid; border-width: 0"| True
|style="border-style: solid; border-width: 0"| Should the task owner be notified 
|-
|style="border-style: solid; border-width: 0 1px 0 0"| processTypeRegex
|style="border-style: solid; border-width: 0"| String
|style="border-style: solid; border-width: 0"| False
|style="border-style: solid; border-width: 0"| Standard java regular expression that must be matched by process definition name for the configuration to be effective
|-
|style="border-style: solid; border-width: 0 1px 0 0"| sendHtml
|style="border-style: solid; border-width: 0"| Boolean
|style="border-style: solid; border-width: 0"| True
|style="border-style: solid; border-width: 0"| Should the e-mail content be send as HTML 
|-
|style="border-style: solid; border-width: 0 1px 0 0"| skipNotification
|style="border-style: solid; border-width: 0"| Boolean
|style="border-style: solid; border-width: 0"| True
|style="border-style: solid; border-width: 0"| Should the notification for task owner be skipped when the state change was triggered by the task owner
|-
|style="border-style: solid; border-width: 0 1px 0 0"| stateRegex
|style="border-style: solid; border-width: 0"| String
|style="border-style: solid; border-width: 0"| False
|style="border-style: solid; border-width: 0"| Standard java regular expression that must be matched by process state name for the configuration to be effective
|-
|style="border-style: solid; border-width: 0 1px 0 0"| templateName
|style="border-style: solid; border-width: 0"| String
|style="border-style: solid; border-width: 0"| True
|style="border-style: solid; border-width: 0"| The name of the BPM Notification e-mail template to be used 
|}


; pt_ext_bpm_notify_template

{|style="border-collapse: separate; border-spacing: 0; border-width: 1px; border-style: solid; border-color: #000; padding: 0"
|-
!style="border-style: solid; border-width: 0 1px 1px 0"| Column name
!style="border-style: solid; border-width: 0 0 1px 0"| Type
!style="border-style: solid; border-width: 0 0 1px 0"| Required
!style="border-style: solid; border-width: 0 0 1px 0"| Role
|-
|style="border-style: solid; border-width: 0 1px 0 0"| id
|style="border-style: solid; border-width: 0"| Long
|style="border-style: solid; border-width: 0"| True
|style="border-style: solid; border-width: 0"| Primary key
|-
|style="border-style: solid; border-width: 0 1px 0 0"| sender
|style="border-style: solid; border-width: 0"| String
|style="border-style: solid; border-width: 0"| True
|style="border-style: solid; border-width: 0"| Sender address, as expected by Java Mail [http://javamail.kenai.com/nonav/javadocs/javax/mail/internet/InternetAddress.html#InternetAddress%28java.lang.String%29 InternetAddress]
|-
|style="border-style: solid; border-width: 0 1px 0 0"| subjectTemplate
|style="border-style: solid; border-width: 0"| String
|style="border-style: solid; border-width: 0"| True
|style="border-style: solid; border-width: 0"| Name of the template that will be used to render subject. Assuming that notification content template name is ''myname'', the corresponding subject template should have it's name constructed like ''myname__subject''.
|-
|style="border-style: solid; border-width: 0 1px 0 0"| templateBody
|style="border-style: solid; border-width: 0"| String
|style="border-style: solid; border-width: 0"| True
|style="border-style: solid; border-width: 0"| Content of the template, as expected by Freemarker [http://freemarker.sourceforge.net/docs/api/freemarker/cache/TemplateLoader.html#findTemplateSource%28java.lang.String%29 TemplateLoader]
|-
|style="border-style: solid; border-width: 0 1px 0 0"| templateName
|style="border-style: solid; border-width: 0"| String
|style="border-style: solid; border-width: 0"| True
|style="border-style: solid; border-width: 0"| Name of the template
|}

==== Properties configuration ====


=== Sample configuration ===

=== Sample template ===

