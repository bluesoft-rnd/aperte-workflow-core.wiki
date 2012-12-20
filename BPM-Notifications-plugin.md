BPM Notifications plugin introduces email notifications, that can be sent to Aperte Workflow users when process state is changed. Entire implementation is based on BPM engine events and external configuration. That way no additional modifications are necessary inside process definitions, cutting down the cost of possible failures and integration tests when change in notification behaviour is required. 


## Plugin capabilities

* Sending email notifications to any email addresses.
* Matching process names with regular expression.
* Matching process states with regular expression.
* Independence from any specific mail vendor or protocol, by using the [Java Mail](http://www.oracle.com/technetwork/java/javamail/index.html).
* Advanced text formatting and transformations, by utilizing the [Freemarker](http://freemarker.sourceforge.net) template engine.


## Plugin downloads

The plugin source code can be obtained from its Aperte Workflow [github repository](https://github.com/bluesoft-rnd/aperte-workflow-core/tree/master/plugins/bpm-notifications/).

Compiled version can be downloaded with Aperte Workflow Bundle from [sourceforge repository](http://sourceforge.net/projects/aperteworkflow/files/).


## Plugin installation

Copy the plugin jar into your existing Aperte Workflow installation. Place it into bundle installation directory. If not changed in PluginServlet init parameters it should be either ```${aperte.workflow.home}/osgi-plugins``` or ```${liferay.home}/osgi-plugins```.


## Plugin configuration

### Database configuration

Plugin runtime configuration is based on following database tables. Because the plugin uses Hibernate as DB abstraction layer the types of the fields were listed as Java types.

#### pt_ext_bpm_notify_config

|**Column name**|**Type**|**Required**|**Default value**|**Description**|
|:--------------|:-------|:-----------|:----------------|:--------------|
| id | Long | True |- | Primary key |
| active | Boolean | False | False | Should this configuration be evaluated by plugin |
| notifyEmailAddresses | String | False |- | Comma separated list of e-mail addresses to notify |
| notifyTaskAssignee | Boolean | True |-  | Should the task owner be notified |
| processTypeRegex | String | False |- | Regular expression (java syntax) that must be matched by process definition name for the configuration to be effective. |
| sendHtml | Boolean | True |- | Should the e-mail content be send as HTML | 
| skipNotification | Boolean | True |- | Should the notification for task owner be skipped when the state change was triggered by the task owner |
| stateRegex | String | False |- | Regular expression (java syntax) that must be matched by process state name for the configuration to be effective |
| templateName | String | True |- | The name of the BPM Notification e-mail template to be used |


#### pt_ext_bpm_notify_template

|**Column name**|**Type**|**Required**|**Default value**|**Description**|
|:--------------|:-------|:-----------|:----------------|:--------------|
| id | Long | True |- | Primary key |
| sender | String | True |- | Sender address, as expected by Java Mail [InternetAddress](http://javamail.kenai.com/nonav/javadocs/javax/mail/internet/InternetAddress.html#InternetAddress%28java.lang.String%29) |
| subjectTemplate | String | True |- | Content of the template that will be rendered as message subject, as expected by Freemarker [TemplateLoader](http://freemarker.sourceforge.net/docs/api/freemarker/cache/TemplateLoader.html#findTemplateSource%28java.lang.String%29) |
| templateBody | String | True |- | Content of the template, as expected by Freemarker [TemplateLoader](http://freemarker.sourceforge.net/docs/api/freemarker/cache/TemplateLoader.html#findTemplateSource%28java.lang.String%29) |
| templateName | String | True |- |  Name of the template |

### Properties configuration 

#### mail.properties

This properties are used to construct [Java Mail](http://www.oracle.com/technetwork/java/javamail/index.html) session with password authentication. User name is stored inside _mail.smtp.user_ and password is stored inside the _mail.smtp.password_ property. For further informations refer to Appendix A of Java Mail Specification.

*WARNING* Since 2.0 this file is used only, when no configuration profile is available.


## Sample sql configuration

```sql
INSERT INTO PT_EXT_BPM_NOTIFY_CONFIG(ID, ACTIVE, NOTIFYEMAILADDRESSES, NOTIFYTASKASSIGNEE, PROCESSTYPEREGEX, SENDHTML, SKIPNOTIFICATION, STATEREGEX, TEMPLATENAME)
VALUES (9999971, TRUE, 'someone1@aperteworkflow.org,someone2@aperteworkflow.org', TRUE, '.*', TRUE, FALSE, '.*', 'state-bpm-notification');

INSERT INTO PT_EXT_BPM_NOTIFY_TEMPLATE(ID, SENDER, SUBJECTTEMPLATE, TEMPLATENAME, TEMPLATEBODY)
VALUES (9999972, 'test@aperteworkflow.org', 'New state of ${process.internalId} - ${process.state}', 'state-bpm-notification', 'Process <b>${process.internalId}</b> experienced a state change to <b>${process.state}</b>, triggered by user <b>${user.login}</b>.<br/><br/>This is also a valid Freemarker template, one can use most of the language features.<br/><br/><#assign x=3><#list 1..x as i>${i}</#list>');
```
## BPM notification portlet (Since 2.0)
BPM Notification GUI is available from admin panel:

[[/images/plugin/bpm-notification/notification_admin.png]]

Or as portlet:

[[/images/plugin/bpm-notification/notification_portlet.png]]

In Admin panel the notification configuration is available out of the box, but as portlet it must be first configured.

### Adding BPM Notification as portlet:
Add BPM notification according to: [[ Adding Widget configuration to GUI]]

1. Add new portlet *"Aperte Workflow User Potlet"*:
[[/images/plugin/bpm-notification/notification_add.png]]
2. Then set *"Preference"* 
[[/images/plugin/bpm-notification/notification_preferences.png]]
3. And move BPM notification to right:
[[/images/plugin/bpm-notification/notification_add2.png]]
Of course you can add more than one widget.
This step take place because, since 2.0 it is possible to have more widget configuration available from portlet.

### Configuring BPM Notification:
 1. First we need to configure account, from which emails will be send,. Its standard  [Java Mail](http://www.oracle.com/technetwork/java/javamail/index.html) configuration:
[[/images/plugin/bpm-notification/notification_account.png]]

On left side is, list of saved connection profiles.

*Some example configurations:*
 * GMAIL via TLS
  * host: smtp.gmail.com
  * port: 587
  * start TLS: true
  * SMPT auth: true
  * user: username@gmail.com
  * password: password


 * GMAIL via SSL
  * host: smtp.gmail.com
  * port: 465
  * socketFactory port: 465
  * socketFactory class: "javax.net.ssl.SSLSocketFactory"
  * SMPT auth: true
  * user: username@gmail.com
  * password: password

 2. Configuring template should not be difficult.

 * Sender: should match email account configured in last step.
 * Body: Here you can construct your own template with using one of preconfigured parameters.

[[/images/plugin/bpm-notification/notification_template.png]]

 3. The last important configuration is: "notification".
 
 * Profile: Chose one of created profile.
 * Template: Chose one of created profile.
 * Active : true if you want to selected notification be active.

The rest of the controls seem to be intuitive, and requires no explanation.

[[/images/plugin/bpm-notification/notification_notification.png]]

 4. "Sent Notification" is a list of all sent notification.
 5. "Others" allows to send test message.